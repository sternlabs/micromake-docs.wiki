## Extruder FAN always ON

Lack of a MOSFET means the FAN is always ON at full blast, making the printer vibrate like a Magic Wand [tm].

We could:

* Find an unused pin on the MCU and wire a MOSFET to control it via software, e.g. turning it OFF once the nozzle is cool enough.
  * **note**: you can use the heated bed output connector for that if you are not using one.
* Put a simple pot and manually control it.