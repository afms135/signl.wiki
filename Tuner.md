Once the key features of the project had been achieved (modifiable effect chain, real-time processing, tunable parameters, visual feedback), all was left to do was to create more plugins. One [idea](https://github.com/afms135/signl/issues/10), highlighted on the 4th of March, was to have a plugin which could help a guitarist (or musician with some other instrument) tune. 

# Naïve Design

Rather than being implemented as a plugin, the Tuner was designed as a third GUI state. This was so that the effect chain could continue to process the audio while the incoming signal was analysed for tuning. Because a tuner applies no processing to the signal - it merely analyses it - this stops the tuner plugin from requiring one of the precious five available spaces in the effect chain.

To determine the frequency response of the incoming signal, the AudioFFT class was used - as it was already in the project, being used for the convolution reverb plugin. The peak of the FFT result was converted to a note (at equal temperment), and the distance of the peak from the exact note was displayed on the screen

The frequency was determined using the following formula:

<p align="center">
  <img src="https://raw.githubusercontent.com/afms135/signl/master/Media/tuner_naive_eqn.gif">
</p>

Where _km_ is the FFT bin with the maximum value, _Fs_ is the sampling rate, and _N_ is the length of the `tuner_array`.

The maximum buffer size of incoming audio was found to be 32768 samples, as any more than this would cause a segmentation fault. With a linear FFT being performed, it was therefore found that the resulting resolution was 1.46Hz. Because the implementation was searching for the peak frequency - for a standard tuning guitar the fundamental frequencies on the fretboard are roughly in the range 100Hz-1kHz - the implementation provided only three or four degrees of separation between the lower notes, seen in the below video (watch as the marking rectangle jumps between discrete positions, rather than moving continuously as the note pitch changes). This was deemed unacceptable for use as a tuning aid.

<p align="center">
  <a href="https://youtu.be/tHRZgi3-ybM">
  <img src="https://github.com/afms135/signl/blob/master/Media/Video%20Thumbnails/naivetuner.png" width=25%><br />Click here to see the Naïve Design Tuner in action.

  </a>
</p>

# Gaussian Interpolation Design

Being unable to increase the resolution (decrease the FFT bin size) without completely changing the DFT algorithm (using non-uniform bin-sizes for example), an investigation was made into interpolation methods. Because the frequency response of a single note shows some effect on more than one FFT bin, it was thought that this could increase measurement accuracy.

[This paper](http://cds.cern.ch/record/738182/files/ab-2004-023) was used as the basis for the interpolation implementation. By using Gaussian windowing of the `tuner_array` prior to the FFT, and Gaussian interpolation of the FFT results, it was expected that the measured frequency would have a far greater resolution.

The Gaussian window function was defined as:

<p align="center">
  <img src="https://raw.githubusercontent.com/afms135/signl/master/Media/tuner_window_eqn.gif">
</p>

Where _0 <= n < N_, _N_ is the length of the `tuner_array`, and _α_ is a variable.

The Gaussian interpolation was defined as:

<p align="center">
  <img src="https://raw.githubusercontent.com/afms135/signl/master/Media/tuner_interp_eqn1.gif">
</p>

Where _M[km]_ is the magnitude of the bin of maximum frequency, _M[km-1]_ and _M[km+1]_ are the magnitudes of the bins to the left and right respectively.

The frequency is then calculated as:

<p align="center">
  <img src="https://raw.githubusercontent.com/afms135/signl/master/Media/tuner_interp_eqn2.gif">
</p>

# Testing

Sine waves were generated at fixed frequencies by a Digital Audio Workstation, and fed into the unit with the Tuner state active. The software was modified to output the measured frequency. The following table shows the results.

<table>
      <th rowspan=3>Actual Frequency (Hz) (Note name)</th>
      <th rowspan=2 colspan=2>Naïve design</th>
      <th rowspan=2 colspan=2>Interpolation only</th>
      <th colspan=4>Window & Interpolation</th>
   <tr>
      <th colspan=2>α=1</th>
      <th colspan=2>α=0.4</th>
   </tr>
   <tr>
      <th>Measured (Hz)</td>
      <th>Relative Error (%)</td>
      <th>Measured (Hz)</td>
      <th>Relative Error (%)</td>
      <th>Measured (Hz)</td>
      <th>Relative Error (%)</td>
      <th>Measured (Hz)</td>
      <th>Relative Error (%)</td>
   </tr>
   <tr>
      <td align=right>51.91 (G#/Ab1)</td>
      <td align=right>51.27</td>
      <td align=right>1.2329</td>
      <td align=right>51.39</td>
      <td align=right>1.0017</td>
      <td align=right>51.66</td>
      <td align=right>0.4816</td>
      <td align=right>51.55</td>
      <td align=right>0.6935</td>
   </tr>
   <tr>
      <td align=right>73.42 (D2)</td>
      <td align=right>73.24</td>
      <td align=right>0.2452</td>
      <td align=right>73.20</td>
      <td align=right>0.2996</td>
      <td align=right>73.20</td>
      <td align=right>0.2996</td>
      <td align=right>73.25</td>
      <td align=right>0.2315</td>
   </tr>
   <tr>
      <td align=right>110.00 (A2)</td>
      <td align=right>109.86</td>
      <td align=right>0.1273</td>
      <td align=right>109.80</td>
      <td align=right>0.1818</td>
      <td align=right>109.68</td>
      <td align=right>0.2909</td>
      <td align=right>109.85</td>
      <td align=right>0.1364</td>
   </tr>
   <tr>
      <td align=right>261.63 (C4)</td>
      <td align=right>260.74</td>
      <td align=right>0.3402</td>
      <td align=right>261.44</td>
      <td align=right>0.0726</td>
      <td align=right>261.38</td>
      <td align=right>0.0956</td>
      <td align=right>261.46</td>
      <td align=right>0.0650</td>
   </tr>
   <tr>
      <td align=right>349.23 (F4)</td>
      <td align=right>348.63</td>
      <td align=right>0.1718</td>
      <td align=right>349.27</td>
      <td align=right>0.0115</td>
      <td align=right>349.31</td>
      <td align=right>0.0229</td>
      <td align=right>349.23</td>
      <td align=right>0.0000</td>
   </tr>
   <tr>
      <td align=right>440.00 (A4)</td>
      <td align=right>440.92</td>
      <td align=right>0.2091</td>
      <td align=right>440.70</td>
      <td align=right>0.1591</td>
      <td align=right>440.50</td>
      <td align=right>0.1136</td>
      <td align=right>440.74</td>
      <td align=right>0.1682</td>
   </tr>
   <tr>
      <td align=right>622.25 (D#/Eb5)</td>
      <td align=right>624.02</td>
      <td align=right>0.2845</td>
      <td align=right>623.82</td>
      <td align=right>0.2523</td>
      <td align=right>623.60</td>
      <td align=right>0.2170</td>
      <td align=right>623.86</td>
      <td align=right>0.2587</td>
   </tr>
   <tr>
      <td align=right>987.77 (B5)</td>
      <td align=right>991.70</td>
      <td align=right>0.3979</td>
      <td align=right>991.55</td>
      <td align=right>0.3827</td>
      <td align=right>991.38</td>
      <td align=right>0.3655</td>
      <td align=right>991.28</td>
      <td align=right>0.3553</td>
   </tr>
   <tr>
      <td align=right>1479.98 (F#/Gb6)</td>
      <td align=right>1486.82</td>
      <td align=right>0.4622</td>
      <td align=right>1486.97</td>
      <td align=right>0.4723</td>
      <td align=right>1487.13</td>
      <td align=right>0.4831</td>
      <td align=right>1486.19</td>
      <td align=right>0.4196</td>
   </tr>
   <tr>
      <th>Average relative error</th>
      <th></th>
      <th align=right>0.3857</th>
      <th></th>
      <th align=right>0.3149</th>
      <th></th>
      <th align=right>0.2633</th>
      <th></th>
      <th align=right>0.2587</th>
   </tr>
</table>

Thence, the Gaussian interpolation and windowing with α=0.4 was chosen. While the results show the accuracy increase, the following video (when compared to the previous video) shows the major increase in resolution - watch as the rectangle marker moves continuously as the pitch of the input changes.

<p align="center">
  <a href="https://youtu.be/X-FqMe5Si9E">
  <img src="https://github.com/afms135/signl/blob/master/Media/Video%20Thumbnails/tuner.png" width=25%><br />Click here to see the Window & Interpolation Tuner in action.

  </a>
</p>

The video also shows that the effect processing is unaltered by the fact that the display is in the Tuner mode.

Now, even at low frequencies, there is enough resolution for the unit to be used as a tuning aid. The tuner adds around 40% to the CPU load of the signl software, as measured by htop on the Raspberry Pi Model 3 B+.