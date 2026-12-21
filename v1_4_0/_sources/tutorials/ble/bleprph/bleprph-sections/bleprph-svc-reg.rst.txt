Service Registration
====================

.. contents::
  :local:
  :depth: 2

Attribute Set
^^^^^^^^^^^^^

The NimBLE host uses a table-based design for GATT server configuration.
The set of supported attributes are expressed as a series of tables that
resides in your C code. When possible, we recommend using a single
monolithic table, as it results in code that is simpler and less error
prone. Multiple tables can be used if it is impractical for the entire
attribute set to live in one place in your code.

*bleprph* uses a single attribute table located in the *gatt\_svr.c*
file, so let's take a look at that now. The attribute table is called
``gatt_svr_svcs``; here are the first several lines from this table:

.. code:: c

    static const struct ble_gatt_svc_def gatt_svr_svcs[] = {
        {
            /*** Service: Security test. */
            .type               = BLE_GATT_SVC_TYPE_PRIMARY,
            .uuid               = &gatt_svr_svc_sec_test_uuid.u,
            .characteristics    = (struct ble_gatt_chr_def[]) { {
                /*** Characteristic: Random number generator. */
                .uuid               = &gatt_svr_chr_sec_test_rand_uuid.u,
                .access_cb          = gatt_svr_chr_access_sec_test,
                .flags              = BLE_GATT_CHR_F_READ | BLE_GATT_CHR_F_READ_ENC,
            }, {
                /*** Characteristic: Static value. */
                .uuid               = &gatt_svr_chr_sec_test_static_uuid.u,
                .access_cb          = gatt_svr_chr_access_sec_test,
                .flags              = BLE_GATT_CHR_F_READ |
                                      BLE_GATT_CHR_F_WRITE | BLE_GATT_CHR_F_WRITE_ENC,
            }, {
        // [...]

As you can see, the table is an array of service definitions (
``struct ble_gatt_svc_def``). This code excerpt contains a small part of
the vendor-specific *security test service*. Note that the mandatory GAP
and GATT services, which expose generic information about a device such
as its name and appearance, are not defined in this table; they are
provided by the ``nimble/host/services/gap`` and
``nimble/host/services/gatt`` packages. Let's now consider the contents
of this table in more detail.

A service definition consists of the following fields:

.. list-table::
   :header-rows: 1

   * - *Field*
     - *Meaning*
     - *Notes*
   * - type
     - Specifies whether this is a primary or secondary service.
     - Secondary services are not very common. When in doubt, specify
       *BLE\_GATT\_SVC\_TYPE\_PRIMARY* for new services.
   * - uuid
     - The UUID of this service.
     - Pointer to a ``ble_uuid_t``. Use the ``BLE_UUID16_DECLARE()`` or ``BLE_UUID128_DECLARE()`` macros, or take the address of the ``u`` member of a ``ble_uuid16_t`` / ``ble_uuid128_t`` variable (e.g. ``&my_uuid.u``).
   * - characteristics
     - The array of characteristics that belong to this service.
     -

A service is little more than a container of characteristics; the
characteristics themselves are where the real action happens. A
characteristic definition consists of the following fields:

.. list-table::
   :header-rows: 1

   * - *Field*
     - *Meaning*
     - *Notes*
   * - uuid
     - The UUID of this characteristic.
     - Pointer to a ``ble_uuid_t``. Use the ``BLE_UUID16_DECLARE()`` or ``BLE_UUID128_DECLARE()`` macros, or take the address of the ``u`` member of a ``ble_uuid16_t`` / ``ble_uuid128_t`` variable (e.g. ``&my_uuid.u``).
   * - access\_cb
     - A callback function that gets executed whenever a peer device
       accesses this characteristic.
     - *For reads:* this function generates the value that gets sent back
       to the peer. *For writes:* this function receives the written value
       as an argument.
   * - flags
     - Indicates which operations are permitted for this characteristic.
       The NimBLE stack responds negatively when a peer attempts an
       unsupported operation.
     - The full list of flags can be found under ``ble_gatt_chr_flags`` in
       `nimble/host/include/host/ble_gatt.h
       <https://github.com/apache/mynewt-nimble/blob/master/nimble/host/include/host/ble_gatt.h>`__.

The access callback is what implements the characteristic's behavior.
Access callbacks are described in detail in the next section: :doc:`BLE
Peripheral - Characteristic Access <bleprph-chr-access>`.

The service definition array and each characteristic definition array is
terminated with an empty entry, represented with a 0. The below code
listing shows the last service in the array, including terminating zeros
for the characteristic array and service array.

.. code-block:: console
    :emphasize-lines: 17,22

    {
        /*** Service: Security test. */
        .type = BLE_GATT_SVC_TYPE_PRIMARY,
        .uuid = &gatt_svr_svc_sec_test_uuid.u,
        .characteristics = (struct ble_gatt_chr_def[]) { {
            /*** Characteristic: Random number generator. */
            .uuid = &gatt_svr_chr_sec_test_rand_uuid.u,
            .access_cb = gatt_svr_chr_access_sec_test,
            .flags = BLE_GATT_CHR_F_READ | BLE_GATT_CHR_F_READ_ENC,
        }, {
            /*** Characteristic: Static value. */
            .uuid = &gatt_svr_chr_sec_test_static_uuid.u,
            .access_cb = gatt_svr_chr_access_sec_test,
            .flags = BLE_GATT_CHR_F_READ |
                     BLE_GATT_CHR_F_WRITE | BLE_GATT_CHR_F_WRITE_ENC,
        }, {
            0, /* No more characteristics in this service. */
        } },
    },

    {
        0, /* No more services. */
    },


Registration function
^^^^^^^^^^^^^^^^^^^^^

After you have created your service table, your app needs to register it
with the NimBLE stack. First, the host needs to know how many resources
(services, characteristics, descriptors) it has to allocate. This is
done by calling the following function:

.. code:: c

    int
    ble_gatts_count_cfg(const struct ble_gatt_svc_def *defs)

Then the services are registered by calling the following function:

.. code:: c

    int
    ble_gatts_add_svcs(const struct ble_gatt_svc_def *svcs)

where *svcs* is table of services to register.

The ``ble_gatts_count_cfg()`` and ``ble_gatts_add_svcs()`` functions
return 0 on success, or a
*BLE_HS_E[...]* error code on failure.

More detailed information about the registration callback function can
be found in the :doc:`BLE User Guide <../../../../network/index>`.

The *bleprph* app registers its services as follows:

.. code:: c

        rc = ble_gatts_count_cfg(gatt_svr_svcs);
        if (rc != 0) {
            return rc;
        }

        rc = ble_gatts_add_svcs(gatt_svr_svcs);
        if (rc != 0) {
            return rc;
        }

which adds services to registration queue. On startup NimBLE host automatically calls ``ble_gatts_start()`` function which makes all registered serivices available to peers.

Descriptors and Included Services
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Your peripheral can also expose descriptors and included services. These
are less common, so they are not covered in this tutorial. For more
information, see the :doc:`BLE User
Guide <../../../../network/index>`.
