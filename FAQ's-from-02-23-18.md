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

The G3/4 Water Flow
Says :  Calc = (NbTopsFan * 60 / 5.5); //(Pulse frequency x 60) / 5.5Q, = flow rate to get liters per hour for 1 second mesurement (duration = 1s = 1000ms).


The G1/2 Water Flow