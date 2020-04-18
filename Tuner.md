Once the jey features of the project had been achieved (modifiable effect chain, real-time processing, tunable parameters, visual feedback), all was left to do was to create more plugins. One [idea](https://github.com/afms135/signl/issues/10), highlighted on the 4th of March, was to have a plugin which could help a guitarist (or musician with some other instrument) tune. 

Effect was created, with the last commit (to date) of the branch [here](https://github.com/afms135/signl/commit/d6a944ba589614cd389db122ca66fb5193d99894), however the branch was not merged to master as the implementation was not as useful as the excpected result.

[Click here to see the Tuner in action.](https://youtu.be/tHRZgi3-ybM)

# Design

Rather than being implemented as a plugin, the Tuner was designed as a third GUI state. This was so that the effect chain could continue to process the audio while the incoming signal was analysed for tuning.

To determine the frequency response of the incoming signal, the AudioFFT class was used - as it was already in the project, being used for the convolution reverb plugin. The peak of the FFT result was converted to a note (at equal temperment), and the distance of the peak from the exact note was displayed on the screen

The maximum buffer size of incoming audio was found to be 32768 samples, as any more than this would cause a segmentation fault. With a linear FFT being performed, it was therefore found that the resulting resolution was 1.46Hz. Because the implementation was searching for the peak frequency - for a standard tuning guitar the fundamental frequencies on the fretboard are roughly in the range 100-1kHz - the implementation provided only three or four degrees of separation between the lower notes. This was deemed unacceptable for use as a tuning aid.
As shown in the video above, the implementation also struggled when the note was too quiet, or when there was irregularities in the sound (fret buzzing, or harmonic shifting).

While non-uniform bin sizes, bandpass filters or other methods could likely improve the usefulness of this implementation, as it was not one of the original aims of the project, no further work was completed on it for the project submission.