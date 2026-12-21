Installing the Cross Tools for ARM
==================================

.. contents::
  :local:
  :depth: 2

This page shows you how to install the tools to build, run, and debug
Mynewt OS applications that run on supported ARM target boards. It shows
you how to install the following tools on Mac OS, Linux and Windows:

-  ARM cross toolchain to compile and build Mynewt applications for the
   target boards.
-  Debuggers to load and debug applications on the target boards.

Installing the ARM Cross Toolchain
----------------------------------

Arm maintains a pre-built GNU toolchain (Arm GNU Toolchain) with gcc and
gdb targeted at embedded Arm processors, including the Cortex-M processor
families. Mynewt OS is built and tested in continuous integration with
Arm GNU Toolchain version 15.2.Rel1. We recommend that you install a
recent release of the Arm GNU Toolchain for the ``arm-none-eabi`` target.

Pre-built packages for Mac OS, Linux and Windows are available from the
`Arm GNU Toolchain downloads page
<https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads>`__.

Installing the ARM Toolchain For Mac OS X
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Download the macOS package (``arm-none-eabi`` target) for your host
architecture from the Arm GNU Toolchain downloads page and install it.
Add the ``bin`` directory of the installed toolchain to your **PATH** and
check that the toolchain is found:

.. code-block:: console

    $ arm-none-eabi-gcc --version
    $ arm-none-eabi-gdb --version

Installing the ARM Toolchain For Linux
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Download the Linux tarball (``arm-none-eabi`` target) for your host
architecture from the Arm GNU Toolchain downloads page, extract it, for
example into **/opt**, and add its ``bin`` directory to your **PATH**.

Alternatively, most Linux distributions provide a packaged toolchain. For
example, on a Debian-based distribution:

.. code-block:: console

    $ sudo apt-get install gcc-arm-none-eabi gdb-multiarch

**Note:** The Mynewt debug scripts use ``arm-none-eabi-gdb`` if it is
available and fall back to ``gdb-multiarch`` otherwise.

Check that the toolchain is found:

.. code-block:: console

    $ arm-none-eabi-gcc --version

Installing the ARM Toolchain for Windows
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#.  Download the Windows installer (``arm-none-eabi`` target) from the
    Arm GNU Toolchain downloads page and run it to install
    arm-none-eabi-gcc and arm-none-eabi-gdb.

    **Notes:**

    - Check the ``Add path to environment variable`` option before you click the ``Finish`` button for the installation.

#.  Check that you are using the installed versions
    arm-none-eabi-gcc and arm-none-eabi-gdb. Open a MinGW terminal and run
    the ``which`` commands.

    **Note:** You must start a new MinGW terminal to inherit the new
    **Path** values.

    .. code-block:: console

        $ which arm-none-eabi-gcc
        $ which arm-none-eabi-gdb

Installing the Debuggers
------------------------

Mynewt uses, depending on the board, either the OpenOCD or SEGGER J-Link
debuggers.

Installing the OpenOCD Debugger
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

OpenOCD (Open On-Chip
Debugger) is open-source software that allows your computer to interface
with the JTAG debug connector on a variety of boards. A JTAG connection
lets you debug and test embedded target devices. For more on OpenOCD go
to http://openocd.org.

OpenOCD version 0.12.0 or newer is recommended. It is available from the
package manager of most operating systems and as prebuilt binaries from
the `xPack OpenOCD <https://xpack-dev-tools.github.io/openocd-xpack/>`__
project for Mac OS, Linux and Windows.

**Note:** Depending on the board, Mynewt can also load images with other
tools such as SEGGER J-Link, pyOCD, nrfjprog/nrfutil or
STM32CubeProgrammer. See the ``MYNEWT_DOWNLOADER`` setting of your BSP
and the scripts in ``repos/apache-mynewt-core/hw/scripts``.

Installing OpenOCD on Mac OS
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#.  Install OpenOCD from Homebrew:

    .. code-block:: console

        $ brew update
        $ brew install open-ocd

#.  Check the OpenOCD version you are using:

    .. code-block:: console

        $ which openocd
        /opt/homebrew/bin/openocd

        $ openocd -v
        Open On-Chip Debugger 0.12.0
        Licensed under GNU GPL v2
        For bug reports, read
                http://openocd.org/doc/doxygen/bugs.html

    You should see version **0.12.0** or newer.

Installing OpenOCD on Linux
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#.  Install OpenOCD with your distribution's package manager, e.g. on
    Debian and Ubuntu:

    .. code-block:: console

        $ sudo apt-get install openocd

    If your distribution ships an older version, download a prebuilt
    binary from `xPack OpenOCD <https://xpack-dev-tools.github.io/openocd-xpack/>`__
    and add its **bin** directory to your **PATH**.

#.  Check the OpenOCD version you are using:

    .. code-block:: console

        $ which openocd
        /usr/bin/openocd
        $ openocd -v
        Open On-Chip Debugger 0.12.0
        Licensed under GNU GPL v2
        For bug reports, read
                http://openocd.org/doc/doxygen/bugs.html

    You should see version **0.12.0** or newer.

    To access debug probes as a regular user you may need to install the
    udev rules shipped with OpenOCD (``60-openocd.rules``) into
    ``/etc/udev/rules.d``.

Installing OpenOCD on Windows
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#.  Download the Windows zip file from
    `xPack OpenOCD <https://xpack-dev-tools.github.io/openocd-xpack/>`__.

#.  Extract it into the **C:\\openocd** folder.

#.  Add the path: **C:\\openocd\\bin** to your Windows User
    **Path** environment variable. Note: You must add **bin** to the path.

#.  Check the OpenOCD version you are using. Open a new MinGW
    terminal and run the following commands:

    **Note:** You must start a new MinGW terminal to inherit the new
    **Path** values.

    .. code-block:: console

        $ which openocd
        /c/openocd/bin/openocd
        $ openocd -v
        Open On-Chip Debugger 0.12.0
        Licensed under GNU GPL v2
        For bug reports, read
                http://openocd.org/doc/doxygen/bugs.html

    You should see version **0.12.0** or newer.

Installing SEGGER J-Link
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You can download and install Segger J-LINK Software and documentation pack from
`SEGGER <https://www.segger.com/jlink-software.html>`__.

**Note:** On Windows, perform the following after the installation:

-  Add the installation destination folder path to your Windows user
   **Path** environment variable. You do not need to add **bin** to the
   path.
-  Open a new MinGW terminal to inherit the new **Path** values.
