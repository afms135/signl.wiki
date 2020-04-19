# Electronics
This section will outline the design of the electronics of the signl project. The electronics are designed as an add-on to the Raspberry Pi 3B+ platform, allowing easy development and expansion.
## System Diagram
The following diagram represents the electronics of _signl_. Components within the dotted line represent software elements and will be discussed  in the [Software Design](https://github.com/afms135/signl/wiki/Software-Design) section.

![](https://github.com/afms135/signl/blob/master/Media/BlockDiagram.png)

## Components
The electronics of this system can be categorised into two functions, processing audio and enabling user interaction. The full KiCAD project files [are stored](https://github.com/afms135/signl/tree/master/Hardware) within the repo. The following sections discuss parts of the schematic.

### Audio Codec

![](https://github.com/afms135/signl/blob/master/Media/audio_interface.png)

The primary component for the real-time audio functionality is the Wolfson WM8731 audio CODEC. This integrated CODEC allows both input and output of audio signals at line and headphone level output. By using an integrated CODEC such as this, analog circuit design is minimised, ensuring signal integrity. The WM8731 can be controlled through I<sup>2</sup>C and audio communicated via the I<sup>2</sup>S digital audio interface, both interfaces are available through the Raspberry Pi GPIO. External passive components were connected according to manufacturer specifications [WM8731 Datasheet](https://statics.cirrus.com/pubs/proDatasheet/WM8731_v4.9.pdf).

### Human Interface

![](https://github.com/afms135/signl/blob/master/Media/human_interface.png)

To allow easy interaction with the GUI, a tactile multi-directional joystick was used. This is easy to implement and allows navigation of multiple menus within the GUI.

Four potentiometers are used to control parameters of the effects selected, allowing fast musical experimentation. To enable communication between the potentiometers and the Raspberry Pi (which has entirely digital GPIO). An additional Analog-to-Digital converter was chosen, which communicates via SPI. The Microchip MCP3004 was used predominantly for its quad-channel and low cost, as it only determines control parameters 10-bit resolution is sufficient.

A clear display is necessary to allow headless operation and improve the overall usability of the device, a simple 128x64 pixel LCD was chosen. The included transflective coating, paired with the monochromatic LCD gives high contrast and visibility to the user. The additional components were chosen based on manufacturer recommendations.

Software classes were written to interface with each of these components, available here: [Software/hw](https://github.com/afms135/signl/tree/master/Software/hw).

## PCB Design

The PCB was designed as a add-on to the Raspberry Pi, to be connected via a 40-pin ribbon cable. This removed the restrictions imposed by the standard Pi-Hat format. The main design goals of this PCB were:
- Ease of physical construction.
- Proper decoupling of integrated components and analog signal integrity.
- Clear on-board marking to ease manufacture.

Relevant 3D models for components were found, enabling a full 3D model of the board and better design of an enclosure. Renders of the PCB included:

![](https://github.com/afms135/signl/blob/master/Hardware/RenderBackPerp.png)

![](https://github.com/afms135/signl/blob/master/Hardware/Render_front.png)

Alongside the main PCB, a secondary PCB design was fabricated to ease mounting of the 1/4" audio jacks. This is only necessary when using the board mount variety of jack and so may not be needed. This does however allow easy disassembly and even changing the design to use any variety of audio connector.

## Physical Construction

![](https://github.com/afms135/signl/blob/master/Media/faceplate_dimensions.png)

The enclosure for signl is designed to fit within a half width studio rack, mounting via the faceplate. The faceplate is constructed of 3mm Acrylic sheet, which can be lasercut and etched. To protect the electronics and house the Raspberry Pi, a box enclosure was also designed though not manufactured (See README.md). 

A rendered model of signl:

![](https://github.com/afms135/signl/blob/master/Media/FullRender.png)

All 3D models are included here: [Hardware/Enclosure](https://github.com/afms135/signl/tree/master/Hardware/Enclosure).

