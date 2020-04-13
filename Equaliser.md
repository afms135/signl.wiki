[Click here for an example of this effect in action.](https://youtu.be/8SMEVX7PXww)

The Equaliser (or Equalizer, or EQ) plugin is a parametric EQ effect implemented via four IIR filters. The incoming signal is routed through each filter in parallel, and the results are summed. The filters are each implemetned via a biquadratic equation. Therefore, each filter has six coefficients, stored in floats, and four z<sup>-1</sup> values, also stored in floats. The output of each filter as calculated via the following formula:

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/eqequation.gif">
</p>

Where y[n] is the output of the filter, and x[n] is the input sample.

The filters are:
* LOW: A 2nd order low pass filter with cutoff frequency = 150Hz
* LOW-MID: A 1st order band pass filter with cutoff frequencies = 150Hz, 300Hz
* HIGH-MID: A 1st order band pass filter with cutoff frequencies = 300Hz, 3kHz
* LOW: A 2nd order high pass filter with cutoff frequency = 3kHz

The plugin is available in the [eq.cpp](https://github.com/afms135/signl/blob/master/Software/effects/eq.cpp) file, and the IIR coefficients were calculated using the [eq.py](https://github.com/afms135/signl/blob/master/Software/effects/eq.py) file.

The gain of the signal from each filter is controlled by the parameters, which have a range from -inf dB to +12 dB.

As with most analog EQ effect pedals, the signal is coloured even when the parameters are set equal. The following graph shows the four filters, and the default colouring.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/eqgraph.png">
</p>