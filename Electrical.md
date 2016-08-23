##Power
_P = power, q = charge, I = current, V = voltage, R = resistence, t = time delta_
```
P = (q * V)/t = I * V  
P = I^2 * R
```

#### Wh to mAh conversion
The electric charge Q(mAh) in milliampere-hours (mAh) is equal to the energy E(Wh) in watt-hours (Wh) times 1000 divided by the voltage V(V) in volts (V):  
`mAh = Wh × 1000 / V`

### Batteries
Voltage * Amps * hours = Wh  
* Since voltage is pretty much fixed for a battery type due to its internal chemistry (alkaline, lithium, lead acid, etc), often only the Amps*hour measurement is printed on the side, expressed in Ah or mAh (1000mAh = 1Ah). To get Wh, multiply the Ah by the nominal voltage  
* 1 Ah means that in theory we can draw 1 Amp of current for one hour, or 0.1A for 10 hours, or 0.01A (also known as 10 mA) for 100 hours.
*  However, the amount of current we can really draw (the power capability) from a battery is often limited. For example, a coin cell that is rated for 1 Ah can't actually provide 1 Amp of current for an hour, in fact it cant even provide 0.1 Amp without overextending itself. Its like saying a human has the capability to travel up to 30 miles: of course running 30 miles is a lot different than walking! Likewise, a 1Ah coin cell has no problem providing a 1mA for 1000 hours but if you try to draw 100mA from it, it'll **last a lot less than 10 hours**.

* For example, in this image, a coin cell can drive a 3.9Kohm resistor and provide 230mAh (which is what its rated for) before dropping to 2V, but if its a 1Kohm resistor, it will only provide 125mAh (image from http://biz.maxell.com/en/product_primary/?pci=9&pn=pb0002)
graph_03.gif

* The way the power capability is measured is in C's. A C is the Amp-hour capacity divided by 1 hour. So the C of a 2Ah battery is 2A. The amount of current a battery 'likes' to have drawn from it is measured in C. **The higher the C the more current you can draw from the battery without exhausting it prematurely**. Lead acid batteries can have very high C values (10C or higher) , and lithium coin cells have very low ones (0.01C)

* Using a multimeter (digital 830): 
    * reading Voltage:  
      RED WIRE: ALWAYS USE RIGHT PLUG(max  600V). DON'T USE THE 10A plug unless you want sparks..  
    * curent:  
      RED WIRE: use 10A plug for positive lead and connect in series

### Motors
* KV = RPM/V(olts)
* lower KV means higher torque (can use a bigger propeller)
* physical size is **diameter x length** eg 35x30mm
* thrust(grams) is ~ 3 x max.power (with recommended propeller)
  
### ESCs (Electronic Speed Controller)  
 * used with brushed (inrunner or outrunner)motors to convert DC from the LiPO into AC

### Propellers
* larger props at lower RPM are more efficient