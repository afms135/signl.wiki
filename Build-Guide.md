First run the following command to start the JACK daemon in the background:

`JACK_NO_AUDIO_RESERVATION=1 jackd -P75 -dalsa -dhw:0 -r48000 -p256 -n2 &`

Then start the _signl_ software:

`./signl`

Once the device has been built and the software installed, visit the [User Guide](https://github.com/afms135/signl/wiki/User-Guide) to see the features.