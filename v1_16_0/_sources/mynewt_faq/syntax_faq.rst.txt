Mynewt FAQ - Syntax, Semantics, Configuration
=============================================

.. contents::
  :local:
  :depth: 1

Floating Point in Mynewt
------------------------

**Q**: I am trying to print floating point in Mynewt using ``console_printf("%f", floating_var)`` but I am unable to do so. 
How do I resolve the issue? I'm aware Mynewt uses baselibc - does it even support floating point?

**A**: Baselibc does support floating point formatting, but it is not enabled
by default.  To enable it, set the following syscfg setting to 1 in your
target: ``FLOAT_USER``

Baselibc's float formatting is limited: it prints three digits after the
decimal point unless a precision is given (e.g. ``%.2f``), supports at most
nine decimal digits and truncates instead of rounding. Releases before
1.16.0 ignored the precision and always printed three digits.

Ending the Delay of a Task Blocking a Call Early
------------------------------------------------

**Q**: I have a task which is blocking on a call to ``os_time_delay()``. What is the recommended way to end the delay 
early in an ISR (e.g. button press)?

**A**: The best way would be to use a semaphore. Initialize the semaphore with a count of 0 (``os_sem_init()``), then 
block on the semaphore with the maximum delay you want to wait for (``os_sem_pend()``).  The button press event would 
wake the first task up early by calling ``os_sem_release()``.

Random Function / Device
------------------------

**Q**: Does Mynewt have a random function or random device?

**A**: ``baselibc`` has ``rand()``, ``crypto/mbedtls`` provides deterministic random bit generators (CTR_DRBG and
HMAC_DRBG), and ``hw/drivers/trng`` provides true random number generator drivers (including the ``trng_sw``
software implementation).

Setting ``serial`` and ``mfghash``
----------------------------------

**Q**: What is ``mfghash``? How do I set ``serial`` and ``mfghash`` (currently blank in my app)?

**A**: ``mfghash`` is computed if you’re using ``newt mfg`` to construct your flash image, and it identifies the build of 
your bootloader. ``newt mfg`` bundles togetherthe bootloader, target image, and other data you’d want to bundle when creating 
an image to burn to flash. See the ``newt mfg`` :doc:`documentation <../newt/command_list/newt_mfg>` for the construction
side of things and ``apache-mynewt-core/sys/mfg/src/mfg.c`` for the firmware side. ``serial`` was intended to be used if you 
want to have your own naming scheme per device when building products; i.e. you want something other than the mcu serial 
number, or if you don’t have serial number available.

Leading Zeros Format in ``printf``
----------------------------------

**Q**: Is there a way to make printf and console_printf honor the leading zeros format? As in: 

``console_printf("%.2d", 5);`` 

outputting "05" instead of as for me now: "2d" ?

**A**: Use ``console_printf("%02d", 5);``. Since release 1.16.0 baselibc also honors the precision, so
``console_printf("%.2d", 5);`` prints "05" as well. Earlier releases ignored it.

Mynewt Equivalent of UNIX ``sleep(3)``
--------------------------------------

**Q**: Is there an equivalent to the UNIX sleep(3)?
  
**A**: ``os_time_delay(OS_TICKS_PER_SEC * secs)``

Alternatives to ``cmsis_nvic.c``
--------------------------------

**Q**: What do I use instead of the full version of ``cmsis_nvic.c`` (i.e. for setting and getting IRQ priorities)?

**A**: Those functions are in the ``core_cmX.h`` files from the CMSIS_5 repository, which ``hw/cmsis-core`` pulls in
as an external repository (``repos/arm-CMSIS_5/CMSIS/Core/Include``).

Implicit Declaration of ``strtok_r()``, ``asprintf()`` or ``strcasecmp()``
-----------------------------------------------------------------------------

**Q**: My code fails to build with ``implicit declaration of function 'strtok_r'`` (or ``asprintf``,
``strsep``, ``strcasecmp``...) although the function is in the C library. Why?

**A**: Mynewt compiles C code with ``-std=c11``. In this strict mode the C library headers only declare
functions defined by ISO C, both with the default baselibc and with newlib nano (``LIBC: nano``). POSIX, BSD and
GNU extensions are declared only when a feature test macro is defined at the top of the source file, before
any ``#include``:

-  ``#define _POSIX_C_SOURCE 200809L`` for POSIX functions such as ``strtok_r()`` or ``strdup()``,
-  ``#define _DEFAULT_SOURCE`` for BSD functions such as ``strsep()``,
-  ``#define _GNU_SOURCE`` for GNU extensions such as ``asprintf()`` (it also enables all of the above).

``strcasecmp()`` and ``strncasecmp()`` are declared in ``<strings.h>``, so include that header instead of
relying on ``<string.h>``.

Choosing the C Library
----------------------

**Q**: Which C library does Mynewt use, and can I change it?

**A**: The ``LIBC`` setting selects the C library. The default is ``baselibc``, a small library maintained in
``@apache-mynewt-core/libc/baselibc``. Set ``LIBC: nano`` to use newlib nano that comes with the Arm GCC
toolchain instead. If several tasks allocate memory from the heap, set ``LIBC_THREAD_SAFE_HEAP_ALLOCATION: 1``
to protect ``malloc()`` and ``free()`` with a mutex; this works with both libraries.
