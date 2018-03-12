Answers to some questons I received
 1. The Flow Meter, I purchased a DIGITEN G3/4" Water Flow Hall Sensor Switch Flow Meter Flowmeter Counter 1-60L/min (Purchased on AMAZON). The specifications are: Frequency: F=5.5 * Q (L / Min), error:2% voltage :3.5-24VDC, current cannot exceed 10mA, 330 pulses/liter, F=onstant * units of flow (L / min) * time (seconds). Flow range:1-60L/min. Maximum current:15 mA(DC 5V). I reviewed the algorithm under your “Flow” programming and I was hoping you could help me with two things: a. Ensure that the algorithm is aligned with the Flow Hall Sensor that I purchased. b. Attempt to change the unit of measure from L/H to Gal/H.

Here is some tech documentation about the sensors I used: 
* https://www.seeedstudio.com/G1%26amp%3B2%26quot%3B-Water-Flow-Sensor-p-635.html
* http://wiki.seeed.cc/G3-4_Water_Flow_sensor/ (same as yours)
* (my version) http://wiki.seeed.cc/G1-8_Water_Flow_Sensor/ => this doc is wrong : correct datasheets are:
 https://www.dfrobot.com/wiki/index.php/Water_Flow_Sensor_-_1/8%22_SKU:_SEN0216 or 
 https://www.indo-ware.com/produk-3840-high-precision-water-flow-sensor--yfs401.html or https://www.elecrow.com/g14-water-flow-sensor-p-789.html

Also 1 Gallon [Fluid, US] = 3.7854118 Liters => so just some mathematics to do and change 612.2 in the file:  https://github.com/flav1972/aquarium/blob/master/flow.ino

2. On the LCD Display, after the Temp Display, and between the flow there is a “0”. Example: 32.5C 0 000L/H. What does that 0 signify?

0 turns to 1 when Heat is turned on

3. Through the menu structure, the 4th option is to perform a Temp Setup. A few questions on this menu area: a. What is the purpose for this area once you enter the settings? b. Is Tresh supposed to signify Threshold? c. What is Swi?

This is used turn on and off the heater.
Tresh is Short for threshold (eg Temp set to 25°C and threshold to 0.5 => turns off at 25.5, turns on at 24.5)
Swi is Switch : the relay on whitch the Heather is connected.


4. On the Top of the LCD, there are 6 “A’s”. I realize what the “A” signifies (i.e. Auto, On, Off, Max). I also realize that I can manually manipulate 2 of the relays and the 2 Mean Well drivers using the push buttons. What are the additional 2 “A”s represent? I assumed it was for the additional 2 relays. Is that true? And if so, can they be manually changed through the push buttons? 

The additional 2 A are because you can have up to 4 relays. The last ones can only be in AUTO or T (output of Temperature control). They cannont be controled by push buttons. (except if you modify hardware and code to manage 2 additional push buttons).

