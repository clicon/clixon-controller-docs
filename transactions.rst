.. _controller_transactions:
.. sectnum::
   :start: 9
   :depth: 3

************
Transactions
************

A basis of controller operation is the use of transactions. Clixon itself has underlying candidate/running datastore transactions. The controller expands the transaction concept to span multiple devices.
There are two such types of composite transactions:

1. `Device connect`: where devices are connected via NETCONF over ssh, key exchange, YANG retrieval and config pull
2. `Config push`: where a service is (optionally) edited, changed device config is pushed to remote devices via NETCONF.
3. `RPC`: where a generic RPC request is sent to devices and wait for replies

.. image:: transaction.jpg
   :width: 100%

Device connect
==============

A `device connect` transaction starts in state `CLOSED` and if succesful stops in `OPEN`. there are multiple intermediate steps as follows (for each device):

1. An SSH session is created to the IP address of the device
2. An SSH login is made which requires:

   a) The device to have enabled a NETCONF ssh sub-system
   b) The public key of the controller to be installed on the device
   c) The public key of the device to be in the `known_hosts` file of the controller
3. A mutual NETCONF `<hello>` exchange
4. Get all YANG schema identifiers from the device using the ietf-netconf-monitoring schema.
5. For each YANG schema identifier, make a `<get-schema>` RPC call (unless already retrieved).
6. Get the full configuration of the device.

Config push
===========
While a `device connect` operates on individual devices, the `config push` transaction operates on all devices. It starts in `OPEN` for all devices and ends in `OPEN` for all devices involved in the transaction:

1. The user edits a service definition and commits
2. The commit triggers PyAPI services code, which rewrites the device config
3. Alternatively, the user edits the device configuration manually
4. The updated device config is validated by the controller
5. The remote device candidate datastore is locked for exclusive access
6. The remote device is checked for updates, if it is out of sync, the transaction is aborted (see `Out-of-sync`_)
7. The new config is pushed to the remote devices
8. The new config is validated on the remote devices
9. If validation succeeds on all remote devices, the new config is committed to all devices
10. If validation is not successful, or only a `push validate` was requested, the config is reverted on all remote devices.
11. The remote device candidate datastores are unlocked

After (9) above it is possible to add an extra step (compiler-option):

10. The new config is retrieved from the device and is installed on the controller

Use the show transaction command to get details about transactions::

   cli> show transaction
       TID Description              State      Result       Devices           Time[s] Reason
   ------- ------------------------ ---------- ---------- -------------- ------------ ------------------------------
      2    Controller connect OPEN  DONE       SUCCESS    1 ok                  0.694 -

The `Devices` column is a compact summary of the per-device results for the
transaction, e.g. ``2 ok``, or ``1 ok, 1 ERROR`` if some devices did not
succeed. See `Per-device result`_ below for the possible per-device result
values, and the ``detail`` keyword (``show transaction detail``) for the full
per-device breakdown, including individual reasons, as XML.

Per-device result
------------------
In addition to the overall transaction `result`, each device involved in a
transaction is tracked individually with its own `result` and optional
`reason`, available via ``show transaction detail`` (or the
``clixon-controller:transactions`` state data). The possible per-device
results are:

* **SUCCESS** - the device completed its part of the transaction normally.
* **SKIPPED** - the device was not part of the transaction, e.g. because it
  is administratively disabled (``enabled false``) or not connected
  (``CLOSED``) when an operation that requires an open connection was
  requested. The `reason` gives more detail, e.g. "disabled" or "closed".
* **FAILED** - the device's part of the transaction failed but was
  successfully reverted, e.g. validation failed on the device and the
  candidate datastore was unlocked. The device connection remains usable.
* **ERROR** - the device's part of the transaction failed in a way that
  could not be safely reverted or recovered, e.g. a connect/device timeout,
  a closed connection or a malformed reply mid-transaction. The device
  connection is set to `CLOSED` and must be reconnected. This includes
  the `connect-timeout` / `device-timeout` cases described in Section
  :ref:`CLI <controller_cli>`.

A device is absent from the per-device list (rather than SKIPPED) if the
transaction has no local edits and no device configuration to consider, see
the detailed state table below.

Out-of-sync
-----------
In step (5) of the push algorithm described above, the remote device is checked for
updates.

The controller employs a raw method for detecting this as follows:

1. Continuosly store the most recent device config on local storage. This is the "SYNCED" configuration, typically stored at `/usr/local/var/controller`. This is either the most recent pull, or most recent push.
2. Get the complete configuration from the device as part of the transaction. This is the `TRANSIENT` configuration.
3. Compare the SYNCED and TRANSIENT configurations. If they differ, the device configuration has changed and the transaction is aborted.

A failed comparison is an indication that the device configuration has
changed, and that therefore the push is unsafe since it may overwrite
configuration entered by another party, such as a manual configuration of the device.

However, some devices rewrite fields automatically.  Particularly in
the case of a `push`, some devices themselves rewrite fields. Examples
include encrypted or generated fdata, such as certs, keys, passwords
or other data which for some reason are transformed at the time of the
(push) commit.

Therefore, these fields cannot be used as a basis for equivalence and
needs to be ignored in the out-of-sync comparison.

A more efficient method, where the device itself provides a value that
changes with its configuration, is described in `Out-of-sync using sync-rpc`_.

Out-of-sync using sync-rpc
--------------------------
Retrieving and comparing the complete device configuration can be slow for large
devices. As an alternative, the controller can instead send a small RPC to
the device and compare its reply with the reply stored last time. This is
enabled by setting the ``sync-rpc`` parameter of a device (or device profile) to
the name of an :ref:`RPC template <controller_cli>`.

The RPC should return something that changes if and only if the device
configuration is changed, such as a commit identifier, a commit timestamp, or a
configuration hash. For example, on Juniper devices
``get-commit-revision-information`` returns the most recent commit
revision. Clixon devices can use the ``commit-info`` RPC, which returns a digest of the
running configuration.

The sync-rpc method works as follows:

1. After a *pull*, and after a successful *push* commit, the controller sends the sync-rpc and stores the reply
   next to the SYNCED configuration (a file named ``device-<name>-SYNCRPC.xml`` in the controller
   data directory).
2. In step (5) of the push algorithm, the controller sends the sync-rpc instead of retrieving the
   full configuration, and compares the reply with the stored one.
3. If they differ, the device is considered out-of-sync and the transaction is aborted with the
   reason ``sync-rpc reply differs``.

If no reply has been stored (for example after a restart of the controller, since stored replies
are removed at startup), or if the template does not exist, the device is considered out-of-sync. Do a
``pull`` to refresh it.

Notes:

* The RPC template is sent as is, with no variables expanded, so it should not need input parameters.
* The ``sync-rpc`` value is read when the device connects. After changing it, reconnect the device
  (``connection reconnect``).
* The method detects *that* the configuration has changed, not *what* has changed. The SYNCED configuration is
  still used for computing the diff to push.
* The ``ignore-compare`` extension does not apply, since the full configurations are not compared.
  If the device commit identifier changes for reasons other than configuration changes, the device will
  be reported as out-of-sync.
* ``show devices <name> check`` still compares the full configuration.

Example configuration, using the Junos RPC above::

   <devices xmlns="http://clicon.org/controller">
      <rpc-template>
         <name>commit-rev</name>
         <config>
            <get-commit-revision-information xmlns="http://yang.juniper.net/junos/rpc/system"/>
         </config>
      </rpc-template>
      <device>
         <name>ptx-ac-1</name>
         <sync-rpc>commit-rev</sync-rpc>
         ...
      </device>
   </devices>

Ignoring fields
---------------
The controller has a mechanism for ignoring device YANG fields by
using a local file that augments the device YANG with an "ignore" extension.

For example, assume a "passwd" field should be ignored in a device YANG. First, add or extend a local YANG file::

   module myext {
      ...
      namespace ""urn:example:ext";
      import device-yang {
         prefix dy;
      }
      import clixon-lib {
         prefix cl;
      }
      augment "/dy:configuration/dy:system/dy:passwd" {
         cl:ignore-compare;
      }

where the clixon-lib "ignore-compare" extension augments the passwd field in the original device YANG.

Then add it to a device or device-profile configuration::

   device-profile my-device {
      ...
      module-set {
         module myext {
            namespace ""urn:example:ext";
         }
      }
      ...
   }

When the device YANG is loaded, it will be augmented with the ignore extension, which the controller will use in its comparison algorithm.

Generic RPC
===========
A `generic RPC` transaction starts in state `OPEN`, sends an RPC to each device in the transaction set, waits for replies in state `RPC_GENERIC` and returns the replies to a client and goes back to `OPEN`.

The transaction is initiated by the `device-template-apply` rpc of type `RPC`.

Example
-------
Generic RPC uses the `template` concept

Device state
------------

The following NETCONF message shows an example of sending the `'stats`` RPC to all openconfig devices::

   <rpc xmlns="urn:ietf:params:xml:ns:netconf:base:1.0" message-id="42">
      <device-template-apply xmlns="http://clicon.org/controller">
         <type>RPC</type>
         <devname>openconfig*</devname>
         <template>stats</template>
         <variables>
            <variable>
               <name>MODULES</name>
               <value>true</value>
            </variable>
         </variables>
      </device-template-apply>
   </rpc>]]>]]>

The code above assumes that an RPC template called ``stats`` has been configured, see the :ref:`CLI section <controller_cli>`. As an alternative a template could be inlined.

Progress
========
Long-running transactions report progress while they execute, both in the CLI
and as NETCONF notifications.

CLI
---
When the CLI waits for a transaction (eg ``commit``, ``commit diff``,
``connection open``, ``pull``, device RPC and state requests) on a terminal,
a status line is shown after about 100ms and updated in place until the
transaction completes::

   Transaction 5 ACTIONS (3s): 1 OK, 1 PUSH-COMMIT, 1 PUSH-WAIT

The line shows the transaction id, the transaction state, elapsed seconds and a
summary of devices. Devices that have reached their goal state (ie left the
transaction successfully) are counted as ``OK``; the remaining devices are
grouped by their current connection state. This makes it easy to see how many
devices are already done versus still being processed. The line is removed when
the transaction completes. Short transactions show no progress. ``Ctrl-C``
terminates the transaction.

NETCONF
-------
A NETCONF client gets the same information by subscribing to the
``controller-transaction-progress`` stream::

   <rpc xmlns="urn:ietf:params:xml:ns:netconf:base:1.0" message-id="1">
      <create-subscription xmlns="urn:ietf:params:xml:ns:netconf:notification:1.0">
         <stream>controller-transaction-progress</stream>
      </create-subscription>
   </rpc>

A ``controller-transaction-progress`` notification is sent on every
transaction state change and device connection state change::

   <notification xmlns="urn:ietf:params:xml:ns:netconf:notification:1.0">
      <eventTime>2026-10-12T07:50:00.000000Z</eventTime>
      <controller-transaction-progress xmlns="http://clicon.org/controller">
         <tid>5</tid>
         <state>ACTIONS</state>
         <device>
            <name>openconfig1</name>
            <conn-state>PUSH-COMMIT</conn-state>
         </device>
         <device>
            <name>openconfig2</name>
            <conn-state>OPEN</conn-state>
            <result>SUCCESS</result>
         </device>
      </controller-transaction-progress>
   </notification>

Each listed device shows its current ``conn-state``. A device that has left the
transaction additionally carries its ``result`` (eg ``SUCCESS``, ``FAILED`` or
``SKIPPED``); it is absent while the device is still active in the
transaction. A client can use this to count finished devices regardless of the
specific end state (which may be ``OPEN`` or, eg on disconnect, ``CLOSED``).

A new subscriber receives progress from the next state change of each ongoing
transaction. The current state may also be sent when subscribing, but a client
should not rely on it.

Progress is only sent on the ``controller-transaction-progress`` stream. When
the transaction completes, a ``controller-transaction`` notification with the
final ``result`` (and ``reason``) is sent on the separate
``controller-transaction`` stream. A client that wants both creates two
subscriptions, starts the transaction (eg ``controller-commit``), and matches
notifications on the ``tid`` in the reply. Subscribe to
``controller-transaction`` before starting the transaction, otherwise the
completion of a fast transaction may be missed.

Detailed state table
====================

The following table illustrates a matrix of operations on the y-axis and device states on the x-axis with the expected behavior in each case.

Device states:

* **1: DISABLED** - Device is administratively disabled (``enabled false``)
* **2: CLOSED** - Device is enabled but not connected
* **3: OPEN** - Device is enabled and connected

Each cell reads as: *action* / *CLI feedback* / *result code*, where the result code is one of:

* **OK** - Transaction success, device success
* **SKIP** - Transaction success, device skipped
* **ABSENT** - Transaction success, device absent
* **FAIL** - Transaction fail, device failed

.. list-table::
   :header-rows: 1
   :widths: 24 19 19 19

   * - Operation
     - 1: DISABLED
     - 2: CLOSED
     - 3: OPEN
   * - **A: Connection open**
     - SKIP / silent / SKIP
     - Connect / silent / OK
     - SKIP / silent / SKIP
   * - **B: Connection close**
     - SKIP / silent / SKIP
     - SKIP / silent / SKIP
     - Close / silent / OK
   * - **C: Pull**
     - SKIP / silent / SKIP
     - SKIP / warning / SKIP
     - Pull / silent / OK
   * - **D: Show devices diff**
     - SKIP / silent / SKIP
     - SKIP / warning / SKIP
     - Show diff / diff shown / OK
   * - **E: Commit push/diff, no edits**

       *(Manual + Service commit + apply)*
     - SKIP / silent / ABSENT
     - SKIP / silent / ABSENT
     - SKIP / silent / ABSENT
   * - **F: Commit push, local edits**

       *(Manual + Service commit + apply)*
     - SKIP (push only local commit) /

       warning / SKIP
     - Cancel apply/commit /

       error / FAIL
     - Apply/commit / silent / OK
   * - **G: Commit diff, local edits**

       *(Manual + Service commit + apply)*
     - Show diff / diff shown / OK
     - Cancel apply/commit /

       error / FAIL
     - Show diff / diff shown / OK
