## Requirements

The Spatial Audio course requires a setup to support multiple inputs and outputs for three of the MCT labs, the Portal at UiO and NTNU, as well as the Video Room. Both Portals, UiO and NTNU share audio via LOLA and the setup receives any computer through the internal sound card in the MIDAS mixer, which is configured to support the necessary routing. In the case of the Video Room it has an independent system and differs from both portals in terms of equipment. The setup for every location is explained below.

## Setup - Portal UiO

This setup allows to send two group of outputs from an external PC connected to the internal card of the MIDAS mixer. Inputs 1-8 from card are sent to LOLA (NTNU) and 9-16 to the local 8-loudspeakers array. Likewise, 8 audio signals are received from LOLA (NTNU) to the local speakers. The complexity of managing multiple outputs requires the equipment illustrated in the image below, as well as a proper signal flow and routing.  

![Portal UiO](https://github.com/MCT-master/portal/blob/master/img/spatial_audio_2021/Portal%20-%20Spatial%20Audio%20Setup.png)

The configuration in the MIDAS mixer needs to be changed in order to support fader control for local inputs, LOLA inputs, and local speakers outputs. The next image shows the state of the mixer for inputs 17-24 (local inputs from card), inputs 25-32 (inputs from LOLA), and buses 9-16 (local 8loudspeakers array).

![mixer 1](https://github.com/MCT-master/portal/blob/master/img/spatial_audio_2021/mixer_2.jpg)

**INPUTS** are mapped accordingly for faders 17-24 to card 9-16. For LOLA, faders 9-16 to local 9-16 which are the inputs that receive LOLA. This configuration is presented below.

![mixer inputs](https://github.com/MCT-master/portal/blob/master/img/spatial_audio_2021/mixer_input.jpg)

The outputs 9-16 are mapped with AES-B 1-8 outputs so that the 8 signals can be sent to the speakers that are connected to the stage box.

![mixer aes b](https://github.com/MCT-master/portal/blob/master/img/spatial_audio_2021/mixer_aes.jpg)

Then, buses from 9 to 16 are assigned to outputs 1 to 8 so that they can control the speaker levels and map the card inputs. In the next image you can note that Output 1 is mapped to MixBux 9, the rest are similar.

![mixer out](https://github.com/MCT-master/portal/blob/master/img/spatial_audio_2021/mixer_out.jpg)

Zoom works independently from physical inputs 23 and 24, that is why it is mapped to faders 9 and 10. The picture below shows the mapping for fader channel 9.

![mixer zoom](https://github.com/MCT-master/portal/blob/master/img/spatial_audio_2021/mixer_zoom_in.jpg)

## Setup - Video Room

The video owns a simpler model which is depicted in the next diagram. There is just one MAC computer in which plugins will be used.

![dungeon setup](https://github.com/MCT-master/portal/blob/master/img/spatial_audio_2021/Dungeon%20-%20Spatial%20Audio%20Setup.png)



