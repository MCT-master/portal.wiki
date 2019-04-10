## Setting up MIDAS with a PC

1. Connect MIDAS to the PC via USB (from the back side)

![DN32-USB](https://github.com/MCT-master/Portal/blob/master/img/DN32-USB_P0BIF_Front_L.png)

2. Installing drivers - Download the PC driver from [this link](https://www.musictribe.com/Categories/Klarkteknik/Signal-Processors/Network-Modules/DN32-USB/p/P0BIF/downloads?active=Downloads). (Mac does not require any drivers)

3. Routing in MIDAS
Go to ROUTING and select “card out” tab to send all inputs from the MIXER to DAW
Here we have selected as this
Expansion card outputs 1-8 and Local 1-8 for input microphones (1 to4)
Expansion card outputs 9-16 and Local 9-16 for (for a jack input and extra mic)
Expansion card outputs 25-32 AND aux 1-6/Mon (Zoom and Lola inputs)

![MIDAS Screen](https://github.com/MCT-master/Portal/blob/master/img/IMG_20190401_112937.jpg)
4. Download the Ableton Template with the correct routing. [Download MCT-MIDAS-OSLO.als](https://github.com/MCT-master/Portal/blob/master/MCT-MIDAS-OSLO.als)

5. Setting up in Ableton
Open preferences- set driver type to ASIO and set Audio device to DN32-USB ASIO driver
Press input config and select the inputs (These are our settings at Oslo).
Before recording make sure to “ARM all tracks”
Record in the arrangement view.
Remember: in the template there is a LIMITER plugin on the master channel.

![https://github.com/MCT-master/Portal/blob/master/img/midas1.jpg](MIDAS Setup 1)

![https://github.com/MCT-master/Portal/blob/master/img/midas2.jpg](MIDAS Setup 2)

6. After the recording, render the file (with optional mixing before hand). The input from the mixer is pre fader (the fader level on the Midas mixer does not have any influence on the actual recording level).


