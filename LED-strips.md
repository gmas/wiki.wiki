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
