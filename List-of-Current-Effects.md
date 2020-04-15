# Overview

The following table lists the effects currently made, the latency incurred by them, and the CPU load each of them entails on a Raspberry Pi 3 B+.

| Effect name | Effect desription | Effect Parameters | Latency incurred (ms) | CPU Load (%) | Video Example |
|-------------|-------------------|-------------------|-----------------------|--------------|---------------|
|No signl|The baseline parameters of the measurement setup (no audio routed through the signl hardware)||0.7 (30 samples @ 44.1kHz)|||
|No effects|The baseline parameters with the signl software running but no effects in the chain||17.2 (759 samples @ 44.1kHz)|51.0||
|Amplifier||Gain|17.2 (758 samples @ 44.1kHz)|52.1||
|[EQ](https://github.com/afms135/signl/wiki/Equaliser)||Low; Low-mid; High-mid; High|17.2 (759 samples @ 44.1kHz)|54.1|[Link](https://youtu.be/klTTlYW0cqM)|
|[Noise Gate](https://github.com/afms135/signl/wiki/Noise-Gate)||Threshold; Attack; Release; Amount|17.3 (762 samples @ 44.1kHz)|55.8||
|Overdrive||Threshold|17.2 (758 samples @ 44.1kHz)|52.2||
|[Reverb](https://github.com/afms135/signl/wiki/Reverb)||Type; Size; Wet-dry; Level|22.5 (944 samples @ 44.1kHz)|129|[Link](https://youtu.be/k1lGXs-a-Tc)|
|[Saturation](https://github.com/afms135/signl/wiki/Saturation)||Gain; Drive; Level|17.2 (758 samples @ 44.1kHz)|52.3|[Link](https://youtu.be/YdkAurKg0TQ)|
|[Tremolo](https://github.com/afms135/signl/wiki/Tremolo)||Period; Cut; Fade; Level|17.2 (757 samples @ 44.1kHz)|51.6|[Link](https://youtu.be/4tspnqTaZAI)|
|[Vinyl](https://github.com/afms135/signl/wiki/Vinyl)||Noise; Scratch; Filter; Dry-wet|17.2 (758 samples @ 44.1kHz)|52.3|[Link](https://youtu.be/nHvLnzhitBw)|

# Latency Testing

The plugin latencies were measured using a Digital Audio Workstation (DAW) and an Audio Interface.

An instrument was plugged into Input A of the Audio Interface. This input was internally routed to Output A, and to the DAW. Output A was connected externally to Input B. Input B was routed internally to the DAW.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Latencytest1.png">
</p>

This setup generated the baseline measurement of 0.7ms.

The connection from Output A to Input B was removed. Instead, Output A was connected to the signl hardware. The output of the signl hardware was connected to Input B. Nothing was changed to the internal routing of the Audio interface, nor to the DAW.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Latencytest2.png">
</p>

This setup was used to measure the latencies incurred by the signl hardware.

# CPU Monitoring

_htop_ was run on the Raspberry Pi Model 3 B+ while the signl software was running, to generate the CPU load values in the above table. Note that the Raspberry Pi Model 3 B+ has four cores, so the maximum CPU load possible is 400%.