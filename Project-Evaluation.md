The following sections list the [User Stories](https://github.com/afms135/signl/wiki/User-Stories) defined at the outset of this project. Each section will use information from other pages of the wiki to determine if the User Story was answered by the project.

### As a user, I want to apply audio effects to my instrument without a noticable latency.

In this project, a software was created for the Rasperry Pi which interfaced with the [custom hardware circuitry](https://github.com/afms135/signl/wiki/Hardware-Design), and a latency of 17.2ms was measured from audio input to audio output. [Multiple audio plugins](https://github.com/afms135/signl/wiki/List-of-Current-Effects) were created which could be run within this software to apply some effect to the audio without increasing this latency. [Buffer-based audio effects](https://github.com/afms135/signl/wiki/Reverb) were also proven to work, however these increased the latency (in the case of the Reverb plugin, by 5.3ms). 

Incoming audio is converted to the digital domain by the Audio CODEC, and transferred to the Raspberry Pi via I2S. The 17.2ms latency is based on the JACK daemon used on the Pi to collect the incoming samples. As long as each effect takes no longer than one sample to process the incoming sample, the daemon takes the processed output and sends it to the Audio CODEC via I2S for conversion to the analogue domain.

The issue of what counts as "noticeable latency" is subjective, and noting that sound takes [around 3ms](https://en.wikipedia.org/wiki/Speed_of_sound) to travel 1m through air the answer becomes even less clear. Nevertheless, it is useful to attempt to find some metric to determine whether the latency incurred by this project is "noticeable". While [30ms](https://ccrma.stanford.edu/groups/soundwire/publications/papers/schuett_honorThesis2002.pdf) is commonly cited for ensemble performance, the authors of this project cited [this paper](https://www.bosepro.community/g/portable/fileSendAction/fcType/0/fcOid/39737446028128322/filePointer/39596708534277207/fodoid/39596708534277203/AES_Latency.pdf) during the initial presentation. As the testing for this project used primarily an electric guitar with wedge speakers (and competing multi-effects units are often advertised for guitarists), the results from Figure 28 of this paper are used to evaluate the project. 17.2ms gives a 'Fair' confidence value of around 70%. The extra 5.3ms from the Reverb plugin however reduce this to 0%.

While the issue of noticeable latency is subjective, these results are consistent with the opinion of the project authors, which is that the signal processing adds no more noticeable latency than [similar audio effects units](https://en.wikipedia.org/wiki/Latency_(audio)#Live_signal_processing).
 
### As a user, I want to alter the parameters of the effects without a noticable latency.

As seen in the [demonstration videos](https://github.com/afms135/signl/wiki/Demonstration), the four control knobs at the bottom of the unit can be used to interact with the effect parameters, even while there is audio being processed.

### As a user, I want to see the current values of the effect parameters.

The [GUI](https://github.com/afms135/signl/wiki/GUI) displays a simple bar for each of the variable parameters (up to four per effect) overlayed on the name of each parameter. These are updated at the same time as the knobs are turned, as seen in the [demonstration videos](https://github.com/afms135/signl/wiki/Demonstration).

### As a user, I want to build a chain of effects, with each one feeding into the next.

As shown in the ["Full Signal Chain" demonstration videos](https://github.com/afms135/signl/wiki/Demonstration), a signal chain can be built up, with the output of each effect being sent to the input of the next. The [effect manager class](https://github.com/afms135/signl/wiki/Back-end-Software) is used to keep track of the current signal chain. 

### As a user, I want to swap the effects with other effects without a noticeable latency.

As shown in the ["Full Signal Chain" demonstration videos](https://github.com/afms135/signl/wiki/Demonstration), effects can be brought into the signal chain using the joystick, with each effect being applied to the audio as it is brought in.

### As a user, I want to see the state of the current effect chain.

The [GUI](https://github.com/afms135/signl/wiki/GUI) displays a sprite, or icon, for each of the effects in the chain. These are updated as the chain is altered, as seen in the [demonstration videos](https://github.com/afms135/signl/wiki/Demonstration). The [effect manager class](https://github.com/afms135/signl/wiki/Back-end-Software) is used to read the state of the current effect chain. 

### As a user, I want to see the volume levels at each point in the signal chain.

When the joystick is pushed in, the [GUI](https://github.com/afms135/signl/wiki/GUI) changes state. In the "Level View" state, volume levels are shown for each point in the signal chain. This is shown in the ["Full Signal Chain" demonstration videos](https://github.com/afms135/signl/wiki/Demonstration).

### As a user, I want an easy-to-understand interface.

To achieve a simple, understandable interface, the hardware interface was limited to four knobs and one joystick. The display is a 128x64 pixel LCD, allowing enough information to be delivered to the user about the state of the current effects chain without the user being overloaded with stats and information. This was a deliberate design choice to ensure that any musician could use the unit, no matter their level of tech-literacy.

### As a user, I want a portable, low cost unit.

The project requires no external hardware (screens, keyboards etc.) after installation is complete.

An enclosure for the unit was designed, although due to manufacturing limitations imposed by unforseen quarantining, it was not fully realised. However, is was designed with a half-rack width, for use with other consumer audio units. The full unit is powered by the Raspberry Pi power cable.

All parts for the project were procured with a £40 budget, not including the Raspberry Pi.

### As a developer, I want clear instructions for reproducing the hardware and software.

A [Build Guide](https://github.com/afms135/signl/wiki/Build-Guide) was written to aid reproducability, and all software _and_ hardware designs (schematics, PCBs, enclosure) are hosted in this repository. 

This Wiki was written to give further aid to anyone wishing to reproduce the system.

### As a developer, I want a template for creating new effects.

Within the Wiki, a page was dedicated to help other developers understand how to [create new effects](https://github.com/afms135/signl/wiki/Effect-Design) for the project, as well as detailed pages for each of the current effects to help developers to modify or extend these effects.

# Conclusion

The User Stories, as set out at the beginning of the project, have all been met. Audio processing effects have been created to show various ways of altering the signal in real-time. These include effects using IIR filters (EQ), FIR filters (Reverb), nonlinear equations (Overdrive, Saturation), amplitude modulation (Tremolo), state-based amplitude modulation (Noise Gate), and additive signals (Vinyl). 

[More effects were identified](https://github.com/afms135/signl/issues), but have not yet been created. However, the various methods of altering the audio signal listed above prove that there is the ability for many different interesting effects to be built for the _signl_ project in the future.

Extended goals, such as the Tuner function, were also met. Between the Tuner and the Levels view, it has been shown that the project can also be used to display information about the audio signal, with or without the processing aspect. The use of display states allows this to be extended further.