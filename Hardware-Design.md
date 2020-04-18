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
To allow easy interaction with the GUI, a tactile multi-directional joystick was used. This is easy to implement and allows navigation of multiple menus within the GUI.

Four potentiometers are used to control parameters of the effects selected, allowing fast musical experimentation. To enable communication between the potentiometers and the Raspberry Pi (which has entirely digital GPIO). An additional Analog-to-Digital converter was chosen, which communicates via SPI. The Microchip MCP3004 was used predominantly for its quad-channel and low cost, as it only determines control parameters 10-bit resolution is sufficient.

A clear display is necessary to allow headless operation and improve the overall usability of the device, a simple 128x64 pixel LCD was chosen. The included transflective coating, paired with the monochromatic LCD gives high contrast and visibility to the user. The additional components were chosen based on manufacturer recommendations.

## PCB Design
![](https://github.com/afms135/signl/blob/master/Hardware/RenderBackPerp.png)

![](https://github.com/afms135/signl/blob/master/Hardware/Render_front.png)

## Physical Construction


