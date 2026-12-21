Advertising
===========

.. contents::
  :local:
  :depth: 2

Overview
^^^^^^^^

A peripheral announces its presence to the world by broadcasting
advertisements. An advertisement typically contains additional
information about the peripheral sending it, such as the device name and
an abbreviated list of supported services. The presence of this
information helps a listening central to determine whether it is
interested in connecting to the peripheral. Advertisements are quite
limited in the amount of information they can contain, so only the most
important information should be included.

When a listening device receives an advertisement, it can choose to
connect to the peripheral, or query the sender for more information.
This second action is known as an *active scan*. A peripheral responds
to an active scan with some extra information that it couldn't fit in
its advertisement. This additional information is known as *scan
response data*. *bleprph* does not configure any scan response data, so
this feature is not discussed in the remainder of this tutorial.

*bleprph* constantly broadcasts advertisements until a central connects
to it. When a connection is terminated, *bleprph* resumes advertising.

Let's take a look at *bleprph*'s advertisement code (*main.c*):

.. code:: c

    /**
     * Enables advertising with the following parameters:
     *     o General discoverable mode.
     *     o Undirected connectable mode.
     */
    static void
    bleprph_advertise(void)
    {
        uint8_t own_addr_type;
        struct ble_gap_adv_params adv_params;
        struct ble_hs_adv_fields fields;
        const char *name;
        int rc;

        /* Figure out address to use while advertising (no privacy for now) */
        rc = ble_hs_id_infer_auto(0, &own_addr_type);
        if (rc != 0) {
            MODLOG_DFLT(ERROR, "error determining address type; rc=%d\n", rc);
            return;
        }

        /**
         *  Set the advertisement data included in our advertisements:
         *     o Flags (indicates advertisement type and other general info).
         *     o Advertising tx power.
         *     o Device name.
         *     o 16-bit service UUIDs (alert notifications).
         */

        memset(&fields, 0, sizeof fields);

        /* Advertise two flags:
         *     o Discoverability in forthcoming advertisement (general)
         *     o BLE-only (BR/EDR unsupported).
         */
        fields.flags = BLE_HS_ADV_F_DISC_GEN |
                       BLE_HS_ADV_F_BREDR_UNSUP;

        /* Indicate that the TX power level field should be included; have the
         * stack fill this value automatically.  This is done by assiging the
         * special value BLE_HS_ADV_TX_PWR_LVL_AUTO.
         */
        fields.tx_pwr_lvl_is_present = 1;
        fields.tx_pwr_lvl = BLE_HS_ADV_TX_PWR_LVL_AUTO;

        name = ble_svc_gap_device_name();
        fields.name = (uint8_t *)name;
        fields.name_len = strlen(name);
        fields.name_is_complete = 1;

        fields.uuids16 = (ble_uuid16_t[]){
            BLE_UUID16_INIT(GATT_SVR_SVC_ALERT_UUID)
        };
        fields.num_uuids16 = 1;
        fields.uuids16_is_complete = 1;

        rc = ble_gap_adv_set_fields(&fields);
        if (rc != 0) {
            MODLOG_DFLT(ERROR, "error setting advertisement data; rc=%d\n", rc);
            return;
        }

        /* Begin advertising. */
        memset(&adv_params, 0, sizeof adv_params);
        adv_params.conn_mode = BLE_GAP_CONN_MODE_UND;
        adv_params.disc_mode = BLE_GAP_DISC_MODE_GEN;
        rc = ble_gap_adv_start(own_addr_type, NULL, BLE_HS_FOREVER,
                               &adv_params, bleprph_gap_event, NULL);
        if (rc != 0) {
            MODLOG_DFLT(ERROR, "error enabling advertisement; rc=%d\n", rc);
            return;
        }
    }

Now let's examine this code in detail.

Setting advertisement data
^^^^^^^^^^^^^^^^^^^^^^^^^^

A NimBLE peripheral specifies what information to include in its
advertisements with the following function:

.. code:: c

    int
    ble_gap_adv_set_fields(const struct ble_hs_adv_fields *adv_fields)

The *adv\_fields* argument specifies the fields and their contents to
include in subsequent advertisements. The Bluetooth `Core Specification
Supplement <https://www.bluetooth.org/DocMan/handlers/DownloadDoc.ashx?doc_id=302735>`__
defines a set of standard fields that can be included in an
advertisement; the member variables of the *struct ble\_hs\_adv\_fields*
type correspond to these standard fields. Information that doesn't fit
neatly into a standard field should be put in the *manufacturing
specific data* field.

As you can see in the above code listing, the
``struct ble_hs_adv_fields`` instance is allocated on the stack. It is
OK to use the stack for this struct and the data it references, as the
``ble_gap_adv_set_fields()`` function makes a copy of all the
advertisement data before it returns.

The code sets the following members of the *struct ble\_hs\_adv\_fields*
instance:

-  flags - general discoverable mode, BR/EDR not supported
-  tx\_pwr\_lvl\_is\_present, tx\_pwr\_lvl - advertised TX power level,
   filled in automatically by the stack
-  name, name\_len, name\_is\_complete - the device name, as configured
   in the GAP service (``ble_svc_gap_device_name()``)
-  uuids16, num\_uuids16, uuids16\_is\_complete - the list of 16-bit
   service UUIDs (here only the alert notification service)

The name fields require some explanation.
Bluetooth specifies two name-related advertisement fields: *Shortened
Local Name* and *Complete Local Name*. Setting the ``name_is_complete``
variable to 1 or 0 tells NimBLE which of these two fields to include in
advertisements. Some other advertisement fields also correspond to
multiple variables in the field struct, so it is a good idea to review
the *ble\_hs\_adv\_fields* reference to make sure you get the details
right in your app.

Begin advertising
^^^^^^^^^^^^^^^^^

An app starts advertising with the following function:

.. code:: c

    int
    ble_gap_adv_start(uint8_t own_addr_type, const ble_addr_t *direct_addr,
                      int32_t duration_ms,
                      const struct ble_gap_adv_params *adv_params,
                      ble_gap_event_fn *cb, void *cb_arg)

This function allows a lot of flexibility, and it might seem daunting at
first glance. *bleprph* specifies a simple set of arguments that is
appropriate for most peripherals: the own address type determined by
``ble_hs_id_infer_auto()``, no direct address (undirected advertising),
an unlimited duration (``BLE_HS_FOREVER``), and advertising parameters
with general discoverable (``disc_mode``) and undirected connectable
(``conn_mode``) modes set in *struct ble\_gap\_adv\_params*. When
getting started on a typical
peripheral, we recommend you use the same arguments as *bleprph*, with
the exception of the last two (*cb* and *cb\_arg*). These last two
arguments will be specific to your app, so let's talk about them.

*cb* is a callback function. It gets executed when a GAP event occurs,
for example when a central connects to
your peripheral after receiving an advertisement. The *cb\_arg* argument
gets passed to the *cb* callback. If your callback doesn't need the
*cb\_arg* parameter, you can do what *bleprph* does and pass *NULL*.
Once a connection is established, the *cb* callback becomes permanently
associated with the connection. All subsequent events related to the
connection are communicated to your app via calls to this callback
function. Connection callbacks are an important part of building a BLE
app, and we examine *bleprph*'s connection callback in detail in the
next section of this tutorial.

**One final note:** Your peripheral automatically stops advertising when
a central connects to it. You can immediately resume advertising if you
want to allow another central to connect, but you will need to do so
explicitly by calling ``ble_gap_adv_start()`` again. Also, be aware
NimBLE's default configuration only allows a single connection at a
time. NimBLE supports multiple concurrent connections, but you must
configure it to do so first.
