# Overview

The following table lists the effects currently made, the latency incurred by them, and the CPU load each of them entails on a Raspberry Pi 3 B+.

| Effect name | Effect desription | Effect Parameters | Latency incurred (ms) | CPU Load (%) | Video Example |
|-------------|-------------------|-------------------|-----------------------|--------------|---------------|
|No signl|The baseline parameters of the measurement setup (no audio routed through the signl hardware)||0.7 (30 samples @ 44.1kHz)|||
|No effects|The baseline parameters with the signl software running but no effects in the chain||17.2 (759 samples @ 44.1kHz)|51.0||
|Amplifier||Gain|17.2 (758 samples @ 44.1kHz)|52.1||
|[EQ](https://github.com/afms135/signl/wiki/Equaliser)|A parametric EQ effect with four parallel filters.|Low; Low-mid; High-mid; High|17.2 (759 samples @ 44.1kHz)|54.1|[Link](https://youtu.be/klTTlYW0cqM)|
|[Noise Gate](https://github.com/afms135/signl/wiki/Noise-Gate)|A gate to attenuate the signal while it is below a set threshold, while leaving it unaffected above the threshold.|Threshold; Attack; Release; Amount|17.3 (762 samples @ 44.1kHz)|55.8||
|[Overdrive](https://github.com/afms135/signl/wiki/Overdrive)|A nonlinear effect to simulate the effect of a guitar overdrive pedal.|Threshold|17.2 (758 samples @ 44.1kHz)|52.2||
|[Reverb](https://github.com/afms135/signl/wiki/Reverb)|A reverberation effect to simulate the effect of a real acoustic space.|Type; Size; Wet-dry; Level|22.5 (944 samples @ 44.1kHz)|129|[Link](https://youtu.be/AYRzLQji43U)|
|[Saturation](https://github.com/afms135/signl/wiki/Saturation)|A nonlinear effect to simulate the effect of saturation caused by some analog medium (tape recorders or valve amplifiers for example).|Gain; Drive; Level|17.2 (758 samples @ 44.1kHz)|52.3|[Link](https://youtu.be/G-kbv8MkwMc)|
|[Tremolo](https://github.com/afms135/signl/wiki/Tremolo)|An amplitude modulation effect.|Period; Cut; Fade; Level|17.2 (757 samples @ 44.1kHz)|51.6|[Link](https://youtu.be/sro5m3ehwaQ)|
|[Vinyl](https://github.com/afms135/signl/wiki/Vinyl)|A combined filter and additive noise effect to simulate the effect of some low-fidelity analog hardware.|Noise; Scratch; Filter; Dry-wet|17.2 (758 samples @ 44.1kHz)|52.3|[Link](https://youtu.be/Z1icfRjlE8I)|

Because the `jackd` daemon handles the audio input and output, the only way an effect can increase the latency is through internal buffering - i.e. an effect storing the input samples for some time before releasing them. The Reverb effect uses this technique. The other effects simply need to complete their processing during one sample period. If an effect was unable to complete its processing, it would not increase the latency, but rather cause a glitch or a pop in the audio output.

# Latency Testing

The plugin latencies were measured using a Digital Audio Workstation (DAW) and an Audio Interface.

An instrument was plugged into Input A of the Audio Interface. This input was internally routed to Output A, and to the DAW. Output A was connected externally to Input B. Input B was routed internally to the DAW.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Latencytest1.png">
</p>

Both inputs were recorded by the DAW, and the waveforms compared. This setup generated the baseline measurement of 0.7ms.

The connection from Output A to Input B was removed. Instead, Output A was connected to the signl hardware. The output of the signl hardware was connected to Input B. Nothing was changed to the internal routing of the Audio interface, nor to the DAW.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Latencytest2.png">
</p>

This setup was used to measure the latencies incurred by the signl hardware. It was also used to produce the examples/graphs of each effect, as found on their individual Wiki pages.

# CPU Monitoring

_htop_ was run on the Raspberry Pi Model 3 B+ while the signl software was running, to generate the CPU load values in the above table. Note that the Raspberry Pi Model 3 B+ has four cores, so the maximum CPU load possible is 400%.