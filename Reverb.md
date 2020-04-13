[Click here for an example of this effect in action.](https://youtu.be/k1lGXs-a-Tc)

The Reverb plugin is a reverberation effect implemented via two FIR filters. The incoming signal is routed through each filter in parallel, and the results are summed, with some mix level. Each filter has five possible impuse responses (IRs), with the first filter generally having shorted IRs than the second. This allows the mixing parameter to have the effect of increasing the 'size' of the reverberation space. The filters are each implemetned via a partitioned non-uniform FFTConvolver, available [here](https://github.com/HiFi-LoFi/FFTConvolver). 

Due to the convolvers requiring an input buffer, this effect builds up a buffer of incoming signals before processing them, increasing the latency. Currently this buffer size is set to 256 samples, equating to a delay of 5.33ms (@48kHz).

The 'Type' parameter has five distinct settings, for switching the IRs into the filters. When this is changed, there might be a slight popping sound as the audio buffers update. Therefore it is not adivsed to changed this parameter while performing. This is audible in the video linked above, at 1m33s, when the Type parameter is switched from 3 to 4.

The 'Size' parameter acts as the mix between the two filters.

The 'Dry-Wet' parameter adjusts the amount of non-filtered (raw) audio that is mixed with the reverberated sound.

The 'Level' parameter can be used to attenuate the output signal from this effect.

The plugin is available in the [reverb.cpp](https://github.com/afms135/signl/blob/master/Software/effects/reverb.cpp) file.