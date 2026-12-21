Pin Wheel Modifications to "Blinky" on STM32F3 Discovery
--------------------------------------------------------

Objective
~~~~~~~~~~~~~~~


Learn how to modify an existing app -- the :doc:`blinky <blinky_STM32F303>` app
-- to light all the LEDs on the STM32F3 Discovery board.

What you need
~~~~~~~~~~~~~

-  Discovery kit with STM32F303VC MCU
-  Laptop running Mac OSX.
-  It is assumed you have already installed and run the
   :doc:`blinky <blinky_STM32F303>` app succesfully.

Since you've already successfully created your blinky app project,
you'll need to modify only one file, main.c, in order to get this app
working.

The main.c file resides in the apps/blinky/src directory in your project
folder so you can edit it with your favorite editor. You'll make the
following changes:

Replace the line:

.. code:: c

    int g_led_pin;

With the line:

.. code:: c

    int g_led_pins[8] = {
        MCU_GPIO_PORTE(8), MCU_GPIO_PORTE(9), MCU_GPIO_PORTE(10), MCU_GPIO_PORTE(11),
        MCU_GPIO_PORTE(12), MCU_GPIO_PORTE(13), MCU_GPIO_PORTE(14), MCU_GPIO_PORTE(15)
    };

So that you now have an array of all 8 LED Pins on the board. The eight
user LEDs (LD3-LD10) are connected to pins PE8-PE15; the BSP only defines
``LED_BLINK_PIN`` (PE9) and ``LED_2`` (PE8), so the pins are listed using
the ``MCU_GPIO_PORTE()`` macro, which is available through ``bsp/bsp.h``.

Delete the lines:

.. code:: c

    g_led_pin = MYNEWT_VAL(LED_BLINK_PIN);
    hal_gpio_init_out(g_led_pin, 1);

And in their place, add the following lines to initialize all the
LED\_PINS correctly:

.. code:: c

    int x;
    for(x = 0; x < 8; x++){
        hal_gpio_init_out(g_led_pins[x], 1);
    }
    int p = 0;

We'll use that 'p' later. Next you'll want to change the line:

.. code:: c

    os_time_delay(OS_TICKS_PER_SEC);

to a shorter time in order to make it a little more interesting. A full
1 second delay doesn't look great, so try ``OS_TICKS_PER_SEC / 10``
(100 milliseconds) for starters and then you can adjust it to your liking.

Finally, change the line:

.. code:: c

    hal_gpio_toggle(g_led_pin);

to look like this:

.. code:: c

    hal_gpio_toggle(g_led_pins[p++]);
    p = (p > 7) ? 0 : p;

Build the target and executables and download the images
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Run the same commands you used on the blinky app to build and load this
one:

.. code-block:: console

    $ newt build stmf3_blinky
    $ newt create-image stmf3_blinky 1.2.3
    App image successfully generated: ~/dev/myproj/bin/targets/stmf3_blinky/app/apps/blinky/blinky.img
    $ newt -v load stmf3_boot
    $ newt -v load stmf3_blinky

Watch the LEDs go round and round
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The colored LEDs should now all light up in succession, and once they're
all lit, they should then go off in the same order. This should repeat
continuously.

If you see anything missing or want to send us feedback, please do so by
signing up for appropriate mailing lists on our `Community Page </community>`_.

Keep on hacking and blinking!
