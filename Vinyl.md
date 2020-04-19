<p align="center">
  <a href="https://youtu.be/Z1icfRjlE8I">
  <img src="https://github.com/afms135/signl/blob/master/Media/Video%20Thumbnails/vinyl.png" width=25%><br />Click for an example of this effect in action.
  </a>
</p>

# Design

The plugin emulates the sound of a Lo-Fi/vinyl effect, by combining a noise floor, randomised scratch/click/pop sounds, and a mid-range bandpass filter.

First, the noise is generated using a random number generator. It is scaled so as to only be a noise floor, however this scaling factor is adjustable. Then, at random intervals, predefined click samples are added to the signal. The frequency of the clicks, while random, can be increased or decreased. This, combined with the noise floor is stored as the _noise\_fx_ signal. 

The input signal is filtered through a first order IIR bandpass filter with cutoff frequencies 300Hz and 600Hz. This is stored as the _filtered_ signal.

The _noise\_fx_ signal, the _filtered_ signal, and the raw incoming signal are mixed in some ratio to create the output signal.

The **Noise** parameter adjusts the level of the _noise\_fx_ signal in the output.

The **Scratch** parameter adjusts the frequency of the scratch/click sound effects added to the signal.

The **Filter** parameter adjusts the level of the _filtered_ signal in the output.

The **Dry-Wet** parameter adjusts the level of the raw incoming signal in the output.

## Testing

The video linked at the top of this page is the best way to hear the result of this plugin.