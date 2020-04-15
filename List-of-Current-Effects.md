The following table lists the effects currently made, the latency incurred by them, and the CPU load each of them entails as measured by htop on a Raspberry Pi 3 B+.

| Effect name | Effect desription | Effect Parameters | Latency incurred (ms) | CPU Load (%) | Video Example |
|-------------|-------------------|-------------------|-----------------------|--------------|---------------|
|No signl|The baseline parameters of the measurement setup (no audio routed through the signl hardware)||0.7 (30 samples @ 44.1kHz)|||
|No effects|The baseline parameters with the signl software running but no effects in the chain||17.2 (759 samples @ 44.1kHz)|51.0||
|Amplifier||Gain|17.2 (758 samples @ 44.1kHz)|52.1||
|[EQ](https://github.com/afms135/signl/wiki/Equaliser)||Low; Low-mid; High-mid; High|17.2 (759 samples @ 44.1kHz)|54.1|[Link](https://youtu.be/8SMEVX7PXww)|
|[Noise Gate](https://github.com/afms135/signl/wiki/Noise-Gate)||Threshold; Attack; Release; Amount|17.3 (762 samples @ 44.1kHz)|55.8||
|Overdrive||Threshold|17.2 (758 samples @ 44.1kHz)|52.2||
|[Reverb](https://github.com/afms135/signl/wiki/Reverb)||Type; Size; Wet-dry; Level|22.5 (944 samples @ 44.1kHz)|129|[Link](https://youtu.be/k1lGXs-a-Tc)|
|[Saturation](https://github.com/afms135/signl/wiki/Saturation)||Gain; Drive; Level|17.2 (758 samples @ 44.1kHz)|52.3|[Link](https://youtu.be/YdkAurKg0TQ)|
|[Tremolo](https://github.com/afms135/signl/wiki/Tremolo)||Period; Cut; Fade; Level|17.2 (757 samples @ 44.1kHz)|51.6|[Link](https://youtu.be/4tspnqTaZAI)|
|[Vinyl](https://github.com/afms135/signl/wiki/Vinyl)||Noise; Scratch; Filter; Dry-wet|17.2 (758 samples @ 44.1kHz)|52.3|[Link](https://youtu.be/nHvLnzhitBw)|