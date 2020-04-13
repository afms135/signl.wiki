This page will document how to reproduce the project.

Prerequisites

Hardware guide

Software Instiallation

Pi config:

Open `/boot/config.txt` in a text editor:

- Comment out `dtparam=audio=on`
- Uncomment `#dtparam=spi=on`
- Add `dtoverlay=audioinjector-wm8731-audio` to end of file
- reboot

Install required libraries:

`sudo apt-get update`

`sudo apt-get install git jackd2 libjack-jackd2-dev`

- remember submodule

How to run

Link to user guide