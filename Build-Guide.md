This page will document how to reproduce the project.

Prerequisites

# Hardware guide

# Software Installation

The hardware can also be configured using the `setup.sh` script in the repository.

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