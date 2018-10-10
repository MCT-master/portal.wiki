[Lola User Manual](https://conts.it/art/lola-project/old-lola-project-web-site/documents/Lola_Manual_1.4.2_rev_001.pdf) 

LOLA stands for Low Latency Audio Visual Streaming System.

LOLA setup in the Portal.

### LOLA system audio setup:

The following LOLA audio setup was tested on 28.08: 
Stereo setup with two Genelec monitors placed in line with an C414 XLS microphone from AKG.
![Stereo setup](https://github.com/MCT-master/Portal/blob/master/40475518_1378323748964368_8772631101928636416_n.jpg)

The microphone polar pattern was set to figure-of-eight. Low sensitivity to sounds arriving 90 degrees of axis allows to cancel out the sound from the speakers placed in line with the microphone. The figure-of-eight pattern was used to avoid the microphone-speaker feedback of the signal sent back and forth between Oslo and Trondheim.

<img src="https://github.com/MCT-master/Portal/blob/master/40455513_1922377584452197_7809594546769100800_n.jpg" width="400" height="700" />

The microphone-speaker setup was placed approximately 1m away from a sound absorbing surface (wall draped with heavy curtains) to counter the high rear sensitivity of the figure-of-eight polar pattern.

A slight low-frequency cut-off at 80 Hz was introduced to avoid “muddy” and bass-heavy signal and increase speech intelligibility. Attenuation level was set to 0 dB.

<img src="https://github.com/MCT-master/Portal/blob/master/40330273_509029842875009_2063204728816271360_n.jpg" width="400" height="700" />

### Testing LOLA against Uninett

There is a running LOLA machine at Uninett (the Norwegian internet provider for universities), which can best tested on the IP 158.38.100.101 (mm-echo.uninett.no). It runs with LOLA version 1.5, with sampling rate 48khz and compressed video.