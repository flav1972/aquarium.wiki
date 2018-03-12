Hey Flav,

Was looking through the flow sensor content you provided as links in your FAQ’s and have a couple of questions:

When looking at your version https://www.seeedstudio.com/G1%26amp%3B2%26quot%3B-Water-Flow-Sensor-p-635.html it shows Pulse frequency (Hz) in Horizontal Test= 7.5Q, Q is flow rate in L/min. (Results in +/- 3% range), but in your program https://github.com/flav1972/aquarium/blob/master/flow.ino, it appears you are using Pulse frequency (Hz) in Horizontal Test= 5.5Q which I think is the Pulse frequency for my style of Sensor (i.e. ¾) defined as Pulse frequency (Hz) in Horizontal Test= 5.5Q, Q is flow rate in L/min. (Results in +/- 3% range) on http://wiki.seeed.cc/G3-4_Water_Flow_sensor/.  In other words:  yours code appears as if it should be using:   7.5Q and not 5.5Q.  let me know.

> _It is possible I did a mistake._

In your FAQ, you note that 1 Gallon [Fluid, US] = 3.7854118 Liters => so just some mathematics to do and change 612.2.  I am sorry to say, that I have been going through your algorithm repeatedly to derive where you are getting the 612.2.  And can’t figure it out.  Can you help me better understand how you come up with the figure 612.2? 

Once again, thank you for your assistance and time…
> Give me some time I'll do that.

My calculation is:
`  // Calc = (NbTopsFan * 60 / 5.5);    // POW110D3B: (Pulse frequency x 60) / 5.5Q, = flow rate in L/hour 

  Calc = 612.2 * NbTopsFan/duration;  // YF-S401: F = 98 * Q in L/min converted to L/h 

                                      //      => 60 * tops/(98*millis/1000) = Q in L/h 

//      => Q(in L/h) =  612.2 * tops/millis`


## The G1/4 Water Flow

### YF-S401
doc says F (frequency) = 98 * Q (flow in L/min)

Q = F/98 = pulses/ sec / 98 = 1000 * pulses/ ms / 98 for flow in L/min

Q = 60 * 1000 / 98 * pulses/ ms = 612.2 * pulses / duration (duration in ms, Q in l/h)

now lets put this in gallons / hour

1 US gallon = 3.78541 liters

So 1 liter = 1/3.78541 = 0.264 gallons

Q in gallons / hours = 0.264 Q in liters / hour

Q = 612.2/3.78541 * pulses /duration = 161.7 * pulses / duration (in gallons / hour)

### another calculation based on another datasheet
(https://media.digikey.com/pdf/Data%20Sheets/DFRobot%20PDFs/SEN0216_Web.pdf)

il says 1 liter = 5880 square waves
for 1 gallon you need x 3.78541 more waves => 1 gallon = 22258.2 pulses

if in an hour you have 22258 pulses then you make 1 gallon/hour

Q = 1/22258 * pulses per hour
in seconds
Q = 3600/22258 * pulses per second
Q = 3600/22258*1000 * pulses per millisecond
Q (in gallons/hour) = 161.7 * pulses/ duration (in ms)

##G3/4

### The G3/4 Water Flow
Datasheet says : Pulse frequency (Hz) in Horizontal Test= 5.5Q,  if the output frequency is 48, then the water flow: 48/5.5= 8.72(L/min)

F [pulses/s] = 5.5 Q [l/min]

Q [l/min] = F[pulses/s] / 5.5

Q [l/min] = pulses / duration [s] / 5.5 = pulses / (duration [ms] / 1000) / 5.5 = 1000 / 5.5 * pulses / duration [ms]

Q [l/hour] = 60 * 1000 / 5.5 * pulses / duration [ms]

Q [gallons/hour] =  60 * 1000 / 5.5 / 3.78541 * pulses / duration [ms] = 2881.88 * pulses / duration [ms]

# Notes
**All this is theory. It has to be checked with testing in real conditions.**
eg: measure real flow (measured quantity of water / duration) check the reading and do at least a [Rule of Three](https://en.wikipedia.org/wiki/Cross-multiplication#Rule_of_Three)

