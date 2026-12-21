Project Sim Slinky
==================

This tutorial shows you how to create, build and run the Slinky
application and communicate with newtmgr for a simulated device. This is
supported on Mac OS and Linux platforms.

.. contents::
  :local:
  :depth: 2

Prerequisites
~~~~~~~~~~~~~

Meet the prerequisites listed in :doc:`Project Slinky <project-slinky>`

Creating a new project
~~~~~~~~~~~~~~~~~~~~~~

Instructions for creating a project are located in the 
:doc:`Basic Setup <../../../get_started/project_create>` section of the 
:doc:`Mynewt Documentation <../../index>`

We will list only the steps here for brevity. 
We will name the project ``slinky``.

.. code-block:: console

    $ newt new slinky
    Downloading project skeleton from apache/mynewt-blinky...
    ...
    Installing skeleton in slinky...
    Project slinky successfully created.
    $ cd slinky
    $ newt upgrade
    Upgrading apache-mynewt-core to version 1.16.0
    Upgrading apache-mynewt-nimble to version 1.11.0
    Upgrading mcuboot to version 2.5.0

Setting up your target build
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Create a target for ``slinky`` using the native bsp. We will list only
the steps and suppress the tool output here for brevity.

.. code-block:: console

        $ newt target create sim_slinky
        $ newt target set sim_slinky bsp=@apache-mynewt-core/hw/bsp/native
        $ newt target set sim_slinky build_profile=debug
        $ newt target set sim_slinky app=@apache-mynewt-core/apps/slinky

Building Your target
~~~~~~~~~~~~~~~~~~~~

To build your target, use ``newt build``. When complete, an executable
file is created.

.. code-block:: console

        $ newt build sim_slinky
        Building target targets/sim_slinky
        Compiling repos/mcuboot/boot/bootutil/src/caps.c
        Compiling repos/mcuboot/boot/bootutil/src/encrypted.c
        Compiling repos/mcuboot/boot/bootutil/src/bootutil_misc.c
        Compiling repos/apache-mynewt-core/apps/slinky/src/main.c
        Compiling repos/mcuboot/boot/bootutil/src/image_ecdsa.c
        Compiling repos/mcuboot/boot/bootutil/src/image_ed25519.c
        Compiling repos/mcuboot/boot/bootutil/src/image_rsa.c
        Compiling repos/apache-mynewt-core/boot/split/src/split_config.c
        Compiling repos/mcuboot/boot/bootutil/src/loader.c

                  ...

        Archiving @apache-mynewt-core_util_rwlock.a
        Archiving @apache-mynewt-core_util_streamer.a
        Linking ~/dev/slinky/bin/targets/sim_slinky/app/@apache-mynewt-core/apps/slinky/slinky.elf
        Target successfully built: targets/sim_slinky

Run the target
~~~~~~~~~~~~~~

Run the executable you have build for the simulated environment. The
serial port name on which the simulated target is connected is shown in
the output when mynewt slinky starts.

.. code-block:: console

        $ ~/dev/slinky/bin/targets/sim_slinky/app/@apache-mynewt-core/apps/slinky/slinky.elf
        uart0 at /dev/ttys005

In this example, the slinky app opened up a com port ``/dev/ttys005``
for communications with newtmgr.

**NOTE:** This application will block. You will need to open a new
console (or execute this in another console) to continue the tutorial.\*

Setting up a connection profile
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You will now set up a connection profile using ``newtmgr`` for the
serial port connection and start communicating with the simulated remote
device.

.. code-block:: console

        $ newtmgr conn add sim1 type=serial connstring=/dev/ttys005
        Connection profile sim1 successfully added
        $ newtmgr conn show
        Connection profiles:
          sim1: type=serial, connstring='/dev/ttys005'

Executing newtmgr commands with the target
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You can now use connection profile ``sim1`` to talk to the running
sim\_slinky. As an example, we will query the running mynewt OS for the
tasks it is running.

.. code-block:: console

        $ newtmgr -c sim1 taskstat
              task    pri tid  runtime      csw    stksz   stkuse last_checkin next_checkin
              idle    255   0      211      207    16384      954        0        0
              main    127   1        0       10    16384     1292        0        0
          native_timer      0   2        0        0    16384      982        0        0
            socket      2   4        0       11     4096     1014        0        0
             task1      8   5        0        3     3072     1002        0        0
             task2      9   6        0        3     1024      974        0        0
          uartpoll      1   3        0      208    16384      982        0        0

As a test command, you can send an arbitrary string to the target and it
will echo that string back in a response to newtmgr.

.. code-block:: console

        $ newtmgr -c sim1 echo "Hello Mynewt"
        Hello Mynewt

In addition to these, you can also examine memory pools (``mpstat``, if the application
includes the ``@apache-mynewt-core/mgmt/smp/smp_os`` package), statistics,
logs, image status (not on sim), and configuration.
