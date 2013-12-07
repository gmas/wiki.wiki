[http://learn.adafruit.com/digital-led-strip](http://learn.adafruit.com/digital-led-strip)

### Materials
1. [DC Power adapter 2.1mm jack to screw terminal block](http://www.adafruit.com/products/368)
2. [5V 10A switching power supply](http://www.adafruit.com/products/658)
3. [5V 2A (2000mA) switching power supply - UL Listed](http://www.adafruit.com/products/276)
4. [Digital RGB LED Weatherproof Strip 32 LED - (1m)](http://www.adafruit.com/products/306)
  * 32 LEDs per meter (16 segments)
  * 2 common-anode RGB LEDs per segment, individually controllable
  * Removable IP65 waterproof casing
  * Maximum 5V @ 120mA draw per 2.5" strip segment (all LEDs on full brightness) - about **2A per meter**
  * 16.5mm (0.65") wide (LPD8806), 4.5mm (0.18") thick with casing on, 62.5mm (2.45") long per segment
  * LED wavelengths: 630nm/530nm/475nm
  * Microcontroller required to control strip
  * these strips ave a definite “in” and “out” end, and the microcontroller must be attached to the “in” end. 
  * At the ends of each strip are four solder pads. the two middle pads are labeled either DI("data in") and CI("clock in") or DO("data out") and CO("clock out"). We want to connect wires to the “in” end, so we’ll use the group of 4 pads labeled GND/DI/CI/+5V.

### Wiring
[Diagram](http://learn.adafruit.com/system/assets/assets/000/001/170/original/lpdarduino.gif?1342739742)
* Connect the Black Ground to any ground pin of the microcontroller (this is for data and power ground)
* Connect the Yellow Clock wire to digital Pin 3 (you can change this later)
* Connect the Green Data wire to digital Pin 2 (you can change this later)
* Connect the Red +5V power wire to your 5V power supply.

### Power
* Each single RGB LED can draw up to 60mA from a 5V supply. That means **a full meter can use nearly 2 Amps**. That’s a peak rate, which assumes that all the LEDs are on at full brightness. If most of the LEDs are kept dim or off (as when animating patterns), the power usage can be 1/3 this or less.
* If you try to power too many LEDs from just one end of the strip, they’ll start to “brown out” the further they are from the power supply.
* When creating longer runs, power should be split and applied every meter. 
* Strands can be powered from either end — “input” and “output” doesn’t apply to power, only the data signals from the microcontroller.
* You can power the Arduino from the same regulated 5V supply as the LEDs — connect to the **5V** pin on the Arduino, not Vin, and don’t use the DC jack on the Arduino.

1. connect ground to both the power supply and microcontroller.
2. connect the 5V line from the power supply to the red wire on the LED strip.