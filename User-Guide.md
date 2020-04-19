<!--- Featuring the 2 minute walkthrough video, this page will detail each feature of the project, and how to use them. --->

# Hardware Overview

This page documents the features of the signl device. Make sure the device has been built according to [these instructions](https://github.com/afms135/signl/wiki/Build-Guide) to access all features of the device.

<img align="right" src="https://github.com/afms135/signl/blob/master/Media/User%20Guide/user00.jpg" width=500>

* **A:** The Inputs - One 1/4" TRS jack for each line level and mic level audio inputs.
* **B:** The Mic Bias - A potentiometer for controlling the incoming gain of the mic input.
* **C:** The Screen - An 128x64 LCD screen for viewing the current state of the audio signal chain.
* **D:** The Knobs - Four control knobs for modifying parameters of each effect in the signal chain.
* **E:** The Joystick - A five-way (up,down,left,right,in) multidirectional joystick for interacting with the signal chain.
* **F:** The Outputs - One 1/4" TRS jack for each line level and headphone level audio outputs.

# Software Overview

A breif overview of the features of the unit are available in the following video.

<p align="center">
  <a href="https://youtu.be/WcyoIrp74zg">
  <img src="https://github.com/afms135/signl/blob/master/Media/Video%20Thumbnails/walkthrough.png" width=25%>
  </a>
</p>

A more in-depth walkthrough is presented in the table below.

<table>
<tbody>
<tr>
<td width=45%>When the software is first started, the default empty signal chain is loaded in. This is evidenced by the empty line at the top of the screen. The upwards arrow indicates which position in the chain we are currently modifying. By default, this is the first position (farthest to the left).</td>
<td width=55%><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user00b.jpg" width="auto"> </td>
</tr>
<tr>
<td>To add an effect into the current position, the joystick is moved up or down, scrolling through the installed effects in alphabetical order. The name of the effect is displayed in the bar in the middle of the screen, and the four adjustable parameters are displayed in the bottom of the screen. Black bars over each parameter name indicate the current value of each parameter.</td>
<td><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user01.jpg" width="auto"></td>
</tr>
<tr>
<td>The four control knobs on the bottom of the unit (labeled A, B, C and D) can be used to modify the parameters. Knob A modifies the top-left parameter, B modifies the bottom-left, C the top-right, and D the bottom-right.</td>
<td><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user02.jpg" width="auto"></td>
</tr>
<tr>
<td>To move to a new position in the signal chain, the joystick is moved left or right. In this new position, a new effect can be loaded in as above. Note that each installed effect will be loaded in with its own defualt parameter values, which are only modified once the control knobs are moved.</td>
<td><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user03.jpg" width="auto"></td>
</tr>
<tr>
<td>The parameters for each effect are adjusted as descirbed above.</td>
<td><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user04.jpg" width="auto"></td>
</tr>
<tr>
<td>Note that the parameters of any effect in the chain will remain constant, until the parameter knobs are adjusted while the effect is selected (by moving left or right along the chain until the arrow is displayed under the effect).</td>
<td><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user05.jpg" width="auto"></td>
</tr>
<tr>
<td>The above steps can be repeated until up to five effects are loaded in, each with its parameters tuned.</td>
<td><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user06.jpg" width="auto"></td>
</tr>
<tr>
<td>The incoming audio signal is routed through each effect sequentially, from left to right, and outputted to the two output 1/4" jacks.</td>
<td><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user07.jpg" width="auto"></td>
</tr>
<tr>
<td>Pushing in the joystick will display the audio levels screen. In this screen, the current signal chain is still visible at the top, but six audio level bars fill the rest of the screen. The first bar represents the incoming audio signal, and the other five bars show the audio level after each effect in the chain.</td>
<td><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user08.jpg" width="auto"></td>
</tr>
<tr>
<td>In this screen, control knob A applies a gain to the incoming signal (before it is processed by the signal chain) between -inf dB and +12 dB, and control knob B applies a similar gain to the outgoing signal (after is has been processed by the signal chain).</td>
<td><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user09.jpg" width="auto"></td>
</tr>
<tr>
<td>If the level at the input, or after any effect in the signal chain, clips (a.k.a. peaks, i.e. exceeds 0dB), a mark will be displayed above the corresponding level bar. Shown in the image, the signal is clipping after it leaves the effect in the fourth position, but the output signal is not being clipped. This is helpful if the audio output is clipping, but the user is unsure which effect is causing it.</td>
<td><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user10.jpg" width="auto"></td>
</tr>
<tr>
<td>Pushing in the joystick once more changes the display state to the Tuner. This displays a note name and a horizontal bar, with a sliding rectangle. The note name is the closest equal temperment note to the current input, and the sliding rectangle shows how far the input is from the true note frequency. This can be used to help the user tune their instrument.</td>
<td><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user11.png" width="auto"></td>
</tr>
<tr>
<td>When the instrument is tuned, the sliding rectangle will move to the middle of the horizontal bar. A joystick push will bring the display state back round to the original parameter view. In the Tuner state, the knobs and joystick direction have no effect (other than the joystick push to switch back to the parameter view). Therefore it can also be used for a user to prevent accidentally changing settings in one of the other states.</td>
<td><img src="https://github.com/afms135/signl/raw/master/Media/User%20Guide/user12.png" width="auto"></td>
</tr>
</tbody>
</table>