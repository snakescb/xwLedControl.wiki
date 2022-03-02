Welcome to the xwLedControl wiki!

# Important - Inline resistors

xwLedControl is using PWM to control the voltage on to the connected LED's, depending on the connected battery and how you program the led objects in your timelines. But the standard xwLedControl is not limiting the current going into your lights, therefore all LED's connected need to have an inline current limiting resistor soldered to them, which is calculated according the maximum current allowed for the LED, and the battery you connect to your device. NEVER connect an LED directly to xwLedControl without inline resistor, you will kill the LED's sooner or later. Some LED's already have the resistors built in, like 12V LED's, LED strips or RGB strips, these you can connect to the controller directly without problem. Check the resistor calculation wiki page for more information.


