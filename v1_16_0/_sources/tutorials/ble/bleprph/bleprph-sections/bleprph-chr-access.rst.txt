Characteristic Access
=====================

.. contents::
  :local:
  :depth: 2

Review
^^^^^^

A characteristic's access callback implements its behavior. Recall that
services and characteristics are registered with NimBLE via attribute
tables. Each characteristic definition in an attribute table contains an
*access_cb* field. The *access_cb* field is an application callback
that gets executed whenever a peer device attempts to read or write the
characteristic.

Earlier in this tutorial, we looked at how *bleprph* implements the
security test service. Let's take another look at how *bleprph*
specifies the first few characteristics in this service.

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

As you can see, *bleprph* uses the same *access_cb* function for all
the security test service characteristics, but the developer could have
implemented separate functions for each characteristic if they
preferred. Here is the *access_cb* function that the security test
service characteristics use:

.. code:: c

    static int
    gatt_svr_chr_access_sec_test(uint16_t conn_handle, uint16_t attr_handle,
                                 struct ble_gatt_access_ctxt *ctxt,
                                 void *arg)
    {
        const ble_uuid_t *uuid;
        int rand_num;
        int rc;

        uuid = ctxt->chr->uuid;

        /* Determine which characteristic is being accessed by examining its
         * 128-bit UUID.
         */

        if (ble_uuid_cmp(uuid, &gatt_svr_chr_sec_test_rand_uuid.u) == 0) {
            assert(ctxt->op == BLE_GATT_ACCESS_OP_READ_CHR);

            /* Respond with a 32-bit random number. */
            rand_num = rand();
            rc = os_mbuf_append(ctxt->om, &rand_num, sizeof rand_num);
            return rc == 0 ? 0 : BLE_ATT_ERR_INSUFFICIENT_RES;
        }

        if (ble_uuid_cmp(uuid, &gatt_svr_chr_sec_test_static_uuid.u) == 0) {
            switch (ctxt->op) {
            case BLE_GATT_ACCESS_OP_READ_CHR:
                rc = os_mbuf_append(ctxt->om, &gatt_svr_sec_test_static_val,
                                    sizeof gatt_svr_sec_test_static_val);
                return rc == 0 ? 0 : BLE_ATT_ERR_INSUFFICIENT_RES;

            case BLE_GATT_ACCESS_OP_WRITE_CHR:
                rc = gatt_svr_chr_write(ctxt->om,
                                        sizeof gatt_svr_sec_test_static_val,
                                        sizeof gatt_svr_sec_test_static_val,
                                        &gatt_svr_sec_test_static_val, NULL);
                return rc;

            default:
                assert(0);
                return BLE_ATT_ERR_UNLIKELY;
            }
        }

        /* Unknown characteristic; the nimble stack should not have called this
        * function.
        */
        assert(0);
        return BLE_ATT_ERR_UNLIKELY;
    }

After you've taken a moment to examine the structure of this function,
let's explore some details.

Function signature
^^^^^^^^^^^^^^^^^^

.. code:: c

    static int
    gatt_svr_chr_access_sec_test(uint16_t conn_handle, uint16_t attr_handle,
                                 struct ble_gatt_access_ctxt *ctxt, void *arg)

A characteristic access function always takes this same set of
parameters and always returns an int. The parameters to this function
type are documented below.

.. list-table::
   :header-rows: 1

   * - **Parameter**
     - **Purpose**
     - **Notes**
   * - conn\_handle
     - Indicates which connection the characteristic access was sent over.
     - Use this value to determine which peer is accessing the
       characteristic.
   * - attr\_handle
     - The low-level ATT handle of the characteristic value attribute.
     - Can be used to determine which characteristic is being accessed if
       you don't want to perform a UUID lookup.
   * - ctxt
     - Contains the information about the access operation.
     - Inspect ``ctxt->op`` to determine the type of operation (read or
       write of a characteristic or descriptor) and read or append the
       attribute data via ``ctxt->om``. For characteristic accesses,
       ``ctxt->chr`` points to the characteristic definition being
       accessed; for descriptor accesses, use ``ctxt->dsc``.

The return value of the access function tells the NimBLE stack how to
respond to the peer performing the operation. A value of 0 indicates
success. For failures, the function returns the specific ATT error code
that the NimBLE stack should respond with. The ATT error codes are
defined in
`nimble/host/include/host/ble\_att.h <https://github.com/apache/mynewt-nimble/blob/master/nimble/host/include/host/ble_att.h>`__.

Determine characteristic being accessed
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code:: c

    ble_uuid_cmp(uuid, &gatt_svr_chr_sec_test_rand_uuid.u)

The function compares UUID with UUIDs of characteristic - if it fits,
characteristic is being accessed. There are two alternative methods *bleprph*
could have used to accomplish this task:

-  Map characteristics to ATT handles during service registration; use
   the *attr\_handle* parameter as a key into this table during
   characteristic access.
-  Implement a dedicated function for each characteristic; each function
   inherently knows which characteristic it corresponds to.

Read access
^^^^^^^^^^^

.. code:: c

        case BLE_GATT_ACCESS_OP_READ_CHR:
            rc = os_mbuf_append(ctxt->om, &gatt_svr_sec_test_static_val,
                                sizeof gatt_svr_sec_test_static_val);
            return rc == 0 ? 0 : BLE_ATT_ERR_INSUFFICIENT_RES;


This code excerpt handles read accesses to the static value
characteristic. *ctxt->om* is a chained memory buffer that, for reads,
the access callback populates with the characteristic data. The returned
value is either 0 for success or *BLE_ATT_ERR_INSUFFICIENT_RES* if the
data could not be appended.

The random number characteristic is handled in the same way. It was
registered as read-only, so its handler only contains an
``assert(ctxt->op == BLE_GATT_ACCESS_OP_READ_CHR)``; this check makes
sure the NimBLE stack is doing its job, as the stack should have
prevented write accesses.

Write access
^^^^^^^^^^^^

.. code:: c
    
    static int
    gatt_svr_chr_write(struct os_mbuf *om, uint16_t min_len, uint16_t max_len,
                       void *dst, uint16_t *len)
    {
        uint16_t om_len;
        int rc;

        om_len = OS_MBUF_PKTLEN(om);
        if (om_len < min_len || om_len > max_len) {
            return BLE_ATT_ERR_INVALID_ATTR_VALUE_LEN;
        }

        rc = ble_hs_mbuf_to_flat(om, dst, max_len, len);
        if (rc != 0) {
            return BLE_ATT_ERR_UNLIKELY;
        }

        return 0;
    }
    // [...]
    case BLE_GATT_ACCESS_OP_WRITE_CHR:
        rc = gatt_svr_chr_write(ctxt->om,
                                sizeof gatt_svr_sec_test_static_val,
                                sizeof gatt_svr_sec_test_static_val,
                                &gatt_svr_sec_test_static_val, NULL);
        return rc;

This code excerpt handles writes to the static value characteristic.
For writes, *ctxt->om* contains the data sent by the peer. The
``gatt_svr_chr_write()`` helper copies it out of the *ctxt->om* buffer
into *gatt_svr_sec_test_static_val* using the ``ble_hs_mbuf_to_flat()``
function. If the length of the written data is greater or smaller than
the length of *gatt_svr_sec_test_static_val*, the helper returns
*BLE_ATT_ERR_INVALID_ATTR_VALUE_LEN*, and the NimBLE stack sends this
ATT error back to the peer. The access callback simply returns the
helper's result.

Many characteristics have strict length requirements for write
operations.