<p align="center">
  <a href="https://youtu.be/AYRzLQji43U">
  <img src="https://github.com/afms135/signl/blob/master/Media/Video%20Thumbnails/reverb.png" width=25%><br />Click for an example of this effect in action.
  </a>
</p>

# Design

The Reverb plugin is a reverberation effect implemented via two FIR filters. The incoming signal is routed through each filter in parallel, and the results are summed, with some mix level. Each filter has five possible impuse responses (IRs), with the first filter generally having shorter IRs than the second. This allows the mixing parameter to have the effect of increasing the 'size' of the reverberation space. The filters are each implemetned via a partitioned non-uniform [FFTConvolver](https://github.com/HiFi-LoFi/FFTConvolver). 

Due to the convolvers requiring an input buffer, this effect builds up a buffer of incoming signals before processing them, increasing the latency. Currently this buffer size is set to 256 samples, equating to a delay of 5.33ms (@48kHz).

The **Type** parameter has five distinct settings, for switching the IRs into the filters. When this is changed, there might be a slight popping sound as the audio buffers update. Therefore it is not adivsed to changed this parameter while performing. This is audible in the video linked above, at 1m33s, when the Type parameter is switched from 3 to 4.

The **Size** parameter acts as the mix between the two filters.

The **Dry-Wet** parameter adjusts the amount of non-filtered (raw) audio that is mixed with the reverberated sound.

The **Level** parameter can be used to attenuate the output signal from this effect.

The plugin is available in the [reverb.cpp](https://github.com/afms135/signl/blob/master/Software/effects/reverb.cpp) file. It is referenced specially in the [Makefile](https://github.com/afms135/signl/blob/master/Software/effects/Makefile), so that the FFT library is compiled into it.

# Testing

The link at the top of the page provides an audible example of the reverb types in action. The following graphs, produced by the data available [here](https://github.com/afms135/signl/tree/master/Media/Testing/Reverb), show the waveforms of a piano note, as it has been passed through each type of reverb. The Dry-Wet and Level parameters were left at their default values when this data was being collected.

## Reverb Type 1

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Testing/Reverb/Type1.png">
</p>

## Reverb Type 2

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Testing/Reverb/Type2.png">
</p>

## Reverb Type 3

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Testing/Reverb/Type3.png">
</p>

## Reverb Type 4

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Testing/Reverb/Type4.png">
</p>

## Reverb Type 5

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Testing/Reverb/Type5.png">
</p>

As can be seen, each reverb type has a unique effect on the signal, and generally speaking, as the size parameter increases, the signal intensity increases (or, stays louder for a longer time).