# Electronics
This section will outline the design of the electronics of the signl project. The electronics are designed as an add-on to the Raspberry Pi 3B+ platform, allowing easy development and expansion.
## System Diagram
The following diagram represents the electronics of _signl_. Components within the dotted line represent software elements and will be discussed  in the [Software Design](https://github.com/afms135/signl/wiki/Software-Design) section.

![](https://github.com/afms135/signl/blob/master/Media/BlockDiagram.png)

## Components
The electronics of this system can be categorised into two functions, processing audio and enabling user interaction. 
### Audio Codec
![](https://github.com/afms135/signl/blob/master/Media/audio_interface.png)
The primary component for the real-time audio functionality is the Wolfson WM8731 audio CODEC. This integrated CODEC allows both input and output of audio signals at line and headphone level output. By using an integrated CODEC such as this, analog circuit design is minimised, ensuring signal integrity. External passive components were connected according to manufacturer specifications [WM8731 Datasheet](https://statics.cirrus.com/pubs/proDatasheet/WM8731_v4.9.pdf).

### Human Interface
![](https://github.com/afms135/signl/blob/master/Media/human_interface.png)

## PCB Design
![](https://github.com/afms135/signl/blob/master/Hardware/RenderBackPerp.png)
![](https://github.com/afms135/signl/blob/master/Hardware/Render_front.png)

## Physical Construction


