Contributing to Newt or Newtmgr Tools
-------------------------------------

Newt and Newtmgr are written in Go (golang). This guide shows you how to
install Go and setup your environment to update and build the tools if
you want to:

-  Build the tools with latest updates from the master branch on Linux
   or Windows platforms.
   **Note:** For Mac OS, you can use the
   ``brew install mynewt-newt --HEAD`` and the
   ``brew install mynewt-newtmgr --HEAD`` commands.

-  Contribute to newt or newtmgr features or fix bugs.

This guide shows you how to perform the following:

1. Install Go on Mac OS X, Linux, Windows. (Tasks that are specific to each
   platform are called out.)
2. Download the source and build the newt or newtmgr tools.
3. Update and rebuild the tools.

.. contents::
  :local:
  :depth: 2

**Note:** You will also need to read and follow the instructions from
the :doc:`../mynewt_faq/index` to set up your git repos to submit changes.

Step 1: Installing Go
~~~~~~~~~~~~~~~~~~~~~

The latest master branch of newt and newtmgr requires Go version 1.25
or higher (see the ``go.mod`` file in each repository). You can skip
this step and proceed to Step 2 if you already have Go version 1.25 or
higher installed.

Installing Go on Mac OS X
^^^^^^^^^^^^^^^^^^^^^^^^^

If you do not have Homebrew installed, follow the instructions at
https://brew.sh to install it.

Use brew to install Go:

.. code-block:: console

    $ brew install go

You can also download the Go package directly from
(https://go.dev/dl/) and install it instead of brewing it.

Installing Go and git on Linux
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block:: console

    sudo apt-get install golang git

**Note:** The Go version packaged by your distribution may be older than
required. In that case download a recent Go release from
https://go.dev/dl/.

Installing Go and git on Windows
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In msys2 terminal type

.. code-block:: console

    pacman -S mingw-w64-x86_64-go git

Make sure to restart msys2 terminal after installation.

Check the installed Go version:

.. code-block:: console

    $ go version

Step 2: Downloading the Source and Building the Tools
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Newt and newtmgr are Go modules (**mynewt.apache.org/newt** and
**mynewt.apache.org/newtmgr**) and have their own git repositories. You
do not need to set up a GOPATH workspace; clone the repositories to any
directory. You can download the source and build one or both tools.

Downloading and Building the Newt Tool
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The newt source is stored in the `Apache Mynewt newt tool repository
mirrored on github <https://github.com/apache/mynewt-newt>`__.

Clone the repository and build the tool with the included ``build.sh``
script:

.. code-block:: console

    $ git clone https://github.com/apache/mynewt-newt
    $ cd mynewt-newt
    $ ./build.sh

The script creates the newt executable at **newt/newt**, relative to
the source directory. Alternatively, build it manually with Go:

.. code-block:: console

    $ cd newt
    $ go build

Copy the newt executable to a directory in your **PATH** (for example
**/usr/local/bin**) and check that you are using it:

.. code-block:: console

    $ which newt
    /usr/local/bin/newt
    $ newt version

Downloading and Building the Newtmgr Tool
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The newtmgr source is stored in the `Apache Mynewt newtmgr tool
repository mirrored on github <https://github.com/apache/mynewt-newtmgr>`__.

Clone the repository and build the tool:

.. code-block:: console

    $ git clone https://github.com/apache/mynewt-newtmgr
    $ cd mynewt-newtmgr/newtmgr
    $ go build

The newtmgr executable is created in the **newtmgr** directory. Copy it
to a directory in your **PATH** and check that you are using it:

.. code-block:: console

    $ which newtmgr
    /usr/local/bin/newtmgr

Step 3: Updating and Rebuilding the Tools
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This section shows you
how to rebuild the newt and newtmgr tools with the latest updates from
the master branch or after you have made changes in your branch.

Here is the general procedure to rebuild either the newt or newtmgr
tool. The only difference is the directory where you will be executing
the commands from. You will need to repeat the procedure to rebuild both
tools.

1. Change to the directory where the local Git repository for the tool
   is cloned.
2. Pull the latest changes from the master branch. If you made changes
   you will need to rebase with **origin master** (See
   :doc:`../mynewt_faq/index`).
3. Build the tool and copy the binary to a directory in your **PATH**.

Get the latest updates from the master branch. If you made changes and
need to rebase with the origin, add the ``--rebase origin master``
arguments to the ``git pull`` command:

.. code-block:: console

    $ git pull

Rebuild the **newt** tool from the root of the mynewt-newt repository:

.. code-block:: console

    $ ./build.sh

Rebuild the **newtmgr** tool from the **newtmgr** directory of the
mynewt-newtmgr repository:

.. code-block:: console

    $ go build

You can run the ``ls -l`` command to check the modification time for the
binary to ensure the new version is built.
