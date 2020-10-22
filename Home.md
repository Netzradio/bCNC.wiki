# My Milling Experience (it is the whole process in which bCNC is a part of)

## My Goal
I jobbed in a Company which had a lot of huge CNC mills, doing incredible precise work. After this I wanted to have such a useful tool as well.
-	Build a CNC machine with a reasonable price.
-	Gain some experience with CNC milling
-	Having a new tool in the workshop.

## The Problem
If you want to build a CNC machine from sketch it is not so easy, the components and the material is expensive. At least if you want to have a machine with a certain precision and performance.
There is also the opportunity to buy a kit from different providers, but it was not the size I had in mind or it was too expensive for a fun project.
-	You need to spend 2000++ Euro for having a working setup
-	The usual budget mills do not meet my expectation regarding size and/or performance 
-	If you build a mill from scratch you need already advanced tooling

## The Opportunity
After some search I found the MPCNC Project. A lot of example projects are displayed in the internet. 
The machine is good for working with wood and aluminum which was my goal. The size was adjustable to my expectations, 3d printing was not a problem and necessary metalwork was easy and finally it could be built for less than 500 Euro. 
So, I decided to go for a CNC mill based on the MPCNC design.
  
•	Complete Design 
•	Detailed Documentation 
•	a lot of feedback to this design available
•	a community supporting the buildup
•	Tutorials for building a running the CNC
•	Can be easily adapted to your expectation
•	No special equipment necessary to build

Since the design was publicly available a lot of modifications and improvements are available as well which is useful to customize the CNC mill.
 

## The Electronic & SW
In general, the Electronic can be selected freely. You can purchase a stock electronic from commercial mills or you can go with open HW and SW projects which are available.
In my case I started with the example setup which was selected by the CNC designer. It was Open Source based and widely known in the 3d printing community.

## The Hardware
To control the CNC an Arduino Mega2560 HW was used with a Ramps 1.4 Daughterboard which was designed for 3d printing.
I found out the GRBL open source project might be a candidate, since it is really meant to drive CNC mills.


## The Final Obstacle
The CNC design required to X and Y motors including an end stop, due to the design. This is a common feature for 3d Printing but not for CNC’s.  
What should I do? 
Driving both motors in series so the electronic deals just with one motor.
Or check the communities for alternatives
=> I did the latter.

## The Software   
### Firmware
•	Marlin is a de-facto standard 
•	feature rich and good maintained
•	supports a lot of different HW
### PC Control Software (GCode Streamer) is a cost-free SW version used mainly for 3d Printing 
-	 A main player in 3d Printing.
-	 Good maintained and stable
-	 Offers a lot of features needed for print preparation and execution.
Having a look into the SW system I realized that it is not fully aligned with purpose to run a CNC, so I started to look for alternatives. The used ecosystem has evolved and grown mainly in the 3d printing community. So, feature implementation and evolution were focusing on 3d printing which was not a surprise.

### Pro’s for the HW & SW
-	Simple SW installation
-	Easy to use
-	Good tutorials
-	Established Communities
-	Probably every possible problem was already handled in forums
### The Con’s
Thinking on operating a CNC instead a 3d Printer things are a little bit different.
-	CNC’s using two coordinate systems
-	Repetier is not built for the way a CNC machine is operated
-	CNC related PC SW will not work with Marlin firmware
-	I can build a working setup, but I cannot dive into the more common CNC SW tools and will face some limitations while operating the CNC machine



### How to continue?
Spending so much time on a machine and not getting the full milling experience.
Replace the electronic with commercial parts or give up on the whole project?
Communities are great to have a look into the topic and to see what solutions are discussed to run a CNC mill.
I found out the GRBL open source project might be a candidate, since it is really meant to drive CNC mills.

## The Final Obstacle

The CNC design required to X and Y motors including an end stop, due to the design. This is a common feature for 3d Printing but not for CNC’s.  
What should I do? 
Driving both motors in series so the electronic deals just with one motor.
Or check the communities for alternatives
=> I did the latter.
  
-	Some enthusiastic people developed the last piece to combine the popular MPCNC design with RAMPS 1.4 HW and GBRL firmware

Having GRBL Mega 5X as firmware finalized the CNC Machine, now having a CNC machine with mature standard features. 

## PC Software Exchange
Since GRBL has become a de-facto standard it was not so hard to find Control software which was compatible.
After the investigation I found out that GBRL might be a good base for further investigation.
Checking the PC Software bCNC turned out to be interesting
-	a lot of features
-	Tutorials available
-	Focusing on CNC milling
-	Open source

## Conclusion
-	Without a detailed understanding of the CNC business I managed to build-up step by step a running machine. 
-	Open Source HW and SW was the key to realize bigger systems without having the necessary expertise. All necessary parts are Open Source projects with a living community.
-	Open Source gives you some flexibility to realize your system.
-	In the very end a complex system can be realized in quite a short amount of time.
-	It became obvious, that Open Source projects evolves in the direction reflecting the field of operation contributors have in mind. 
-	De-facto Standards assure that different systems can work together, and that different technology can be replaced with a solution which fits best.
-	Open Source is a way to share and multiply experience in working solutions.
-	Open Source allows an inexpensive way to test and realize something and the communities are helping if you struggle with a certain issue.
-	Working together allows you to benefit from fast growing set of functionalities and support.
-	De-facto Standard HW is available for a cheaper price
