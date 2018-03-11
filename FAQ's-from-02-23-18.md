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

### The G3/4 Water Flow
Says :  Calc = (NbTopsFan * 60 / 5.5); //(Pulse frequency x 60) / 5.5Q, = flow rate to get liters per minute for 1 second mesurement (duration = 1s = 1000ms). one of the comments of https://www.seeed.cc/topic_detail.html?id=575 says the code is wrong. to get L/h need to multiply by 3600 => 


The G1/2 Water Flow

### YF-S401
doc says F (frequency) = 98 * Q (flow in L/min)

Q = F/98 = ticks / sec / 98 = 1000 * ticks / ms / 98 for flow in L/min

Q = 60 * 1000 / 98 * ticks / ms = 612.2 * ticks / duration (duration in ms, Q in l/h)

now lets put this in gallons / hour

1 US gallon = 3.78541 liters

So 1 liter = 1/3.78541 = 0.264 gallons

Q in gallons / hours = 0.264 Q in liters / hour

Q = 612.2/3.78541 * ticks /duration = 161.7 * ticks / duration (in gallons / hour)

### another calculation based on another datasheet
(https://media.digikey.com/pdf/Data%20Sheets/DFRobot%20PDFs/SEN0216_Web.pdf)

il says 1 liter = 5880 square waves
for 1 gallon you need x 3.78541 more waves => 1 gallon = 22258.2 ticks

if in an hour you have 22258 ticks then you make 1 gallon/hour

Q = 1/22258 * ticks per hour
in seconds
Q = 3600/22258 * ticks per second
Q = 3600/22258*1000 * ticks per millisecond
Q (in gallons/hour) = 161.7 * ticks / duration (in ms)

##G3/4

Datasheet says : Pulse frequency (Hz) in Horizontal Test= 5.5Q,  if the output frequency is 48, then the water flow: 48/5.5= 8.72(L/min)

F [ticks/s] = 5.5 Q [l/min]

Q [l/min] = F[ticks/s] / 5.5

Q [l/min] = ticks / duration [s] / 5.5 = ticks / (duration [ms] / 1000) / 5.5 = 1000 / 5.5 * ticks / duration [ms]

Q [l/hour] = 60 * 1000 / 5.5 * ticks / duration [ms]

Q [gallons/hour] =  60 * 1000 / 5.5 / 3.78541 * ticks / duration [ms] = 2881.88 * ticks / duration [ms]



