This page will document how to reproduce the project.

Prerequisites

# Hardware guide

# Software Installation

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

`JACK_NO_AUDIO_RESERVATION=1 jackd -P75 -dalsa -dhw:0 -r48000 -p256 -n2`

`./signl`

Once the device has been built and the software installed, visit the [User Guide](https://github.com/afms135/signl/wiki/User-Guide) to see the features.