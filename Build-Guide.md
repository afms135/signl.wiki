This page documents how to reproduce the project.

# Prerequisites
- Main signl printed circuit [board](https://github.com/afms135/signl/tree/master/Hardware/gerbers).
- 4x 1/4" Stereo audio jack breakout [boards](https://github.com/afms135/signl/tree/master/Hardware%20Accessories/Jack%20Breakout/Traces).
- Components listed in [Parts List.](https://github.com/afms135/signl/wiki/Parts-List)

# Hardware guide
## Electronics
- Solder all components to the main PCB, except the LCD display. The silkscreen references in the [Parts List](https://github.com/afms135/signl/wiki/Parts-List) can be used to match components to the [PCB](https://github.com/afms135/signl/tree/master/Hardware/gerbers). To ease assembly, follow the [interactive BoM](http://afms135.github.io/signl/bom.html).

- Use solder to bridge the on-board jumper, which determines the I<sup>2</sup>C address of the Audio CODEC chip. When connected to ground (marked 1 on silkscreen), the I<sup>2</sup>C address will be 0x1A.
- Space the LCD at approximately 5mm before soldering, this will account for the joystick height allowing correct alignment to the lasercut faceplate.
- Solder the jack breakout boards and connect via 22AWG stranded wire and molex crimped connectors.
- Connect signl to the Raspberry Pi GPIO via a [40-pin GPIO female-female cable](https://thepihut.com/products/gpio-ribbon-cable-for-raspberry-pi-40-pins).

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/PCBreal.jpeg" width=40%>
  <img src="https://github.com/afms135/signl/blob/master/Media/PCBreal_front.jpeg" width=40%>
</p>

The electronics construction is now complete.

## Mechanical
- Using the included .DXF files located at [Hardware/Enclosure/FaceplateBACK.DXF](https://github.com/afms135/signl/blob/master/Hardware/Enclosure/FaceplateBACK.DXF) and [Hardware/Enclosure/FaceplateFRONT.DXF](https://github.com/afms135/signl/blob/master/Hardware/Enclosure/FaceplateFRONT.DXF), the faceplate can be lasercut. Online services are also available to perform this.
- Locate the assembled circuit board against the lasercut components and affix using M2 machine screws.
- Solidworks and .STEP files ([Hardware/Enclosure/Box.SLDPRT](https://github.com/afms135/signl/tree/master/Hardware/Enclosure)) have been included to allow 3D printing of a box enclosure, which may also be affixed using M2 fasteners. 
- 3D print and attach the joystick button ([Hardware/Enclosure/JoystickButton.STEP](https://github.com/afms135/signl/blob/master/Hardware/Enclosure/JoystickButton.STEP)).
- Optionally: To mark the inputs and outputs (and make it look great!), designs for a [vinyl graphic](https://github.com/afms135/signl/blob/master/Hardware/Enclosure/Faceplate%20Graphics.pdf) are available. Simply print onto self-adhesive vinyl sheet and adhere it to the faceplate.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/MidAssembly.jpg" width=40%>
  <img src="https://github.com/afms135/signl/blob/master/Media/Photo.jpg" width=40%>
</p>

The mechanical construction of the project is complete.

# Software Installation

The software can be configured using the `setup.sh` script in the repository. Alternatively, the following steps can be followed.

**1. Pi Configuration**

Open `/boot/config.txt` in a text editor:

- Comment out `dtparam=audio=on`
- Uncomment `#dtparam=spi=on`
- Add `dtoverlay=audioinjector-wm8731-audio` to end of file
- reboot

**2. Install required libraries:**

`sudo apt-get update`

`sudo apt-get install git jackd2 libjack-jackd2-dev`

**3. Clone the signl repo:**

`git clone --recurse-submodules https://github.com/afms135/signl.git`

**4. Make**

`cd Software/`

`make`

**5. Run the software**

First run the following command to start the JACK daemon in the background:

`JACK_NO_AUDIO_RESERVATION=1 jackd -P75 -dalsa -dhw:0 -r48000 -p256 -n2 &`

This configures JACK using a 48kHz sample rate and with a buffer size of 256 samples.

Then start the _signl_ software:

`./signl`

Once the device has been built and the software installed, visit the [User Guide](https://github.com/afms135/signl/wiki/User-Guide) to see the features.