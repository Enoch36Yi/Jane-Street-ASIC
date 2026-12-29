# Jane-Street-ASIC

Submission to [Jane Street’s Protocol Emulator ASIC Competition](https://blog.janestreet.com/protocol-emulator-asic-competition/).

## Programmable ASIC

A programmable peripheral emulator for reproducing sensor traffic and communication faults on the test bench. The original [GASLEAD](https://github.com/Enoch36Yi/GASLEAD-IC) proposal targets Hardcaml / OCaml and the IHP 130 nm CMOS5L process.

## Design

I can open the same valve twice, but I can’t reproduce every vibration the accelerometer picked up the first time.

For GASLEAD, the emulator takes the ADC’s place on the test bench. A host supplies a recording, and the emulator presents the samples to the [DSP’s SPI receiver](https://github.com/Enoch36Yi/GASLEAD-IC/blob/main/DSP/spi-receiver/README.md). That lets me run the same input through each revision of the DSP and interrupt a transfer at a specific conversion.

<pre>
       Host computer
              ↓
   Programmable emulator
              │ SPI
              ▼
       <a href="https://github.com/Enoch36Yi/GASLEAD-IC/blob/main/DSP/README.md">Streaming DSP</a>
              ↓
       <a href="https://github.com/Enoch36Yi/GASLEAD-IC/blob/main/MCU/README.md">MCU classifier</a>
</pre>

## Verification

| Replay test | Expected behavior |
|---|---|
| Run the same recording twice | The accepted samples, conversion IDs and frame powers match. |
| Read the same conversion twice | The [sample validator](https://github.com/Enoch36Yi/GASLEAD-IC/blob/main/DSP/spi-receiver/sample-validator/README.md) accepts the sample once. |
| Send two equal amplitudes with consecutive IDs | The validator accepts both samples. |
| Skip a conversion | The next accepted sample marks a discontinuity and starts a new history. |

## GASLEAD Integration

The emulator supplies test data. A future [production DSP ASIC](https://github.com/Enoch36Yi/GASLEAD-IC#from-fpga-to-asic) would process live sensor data in the field.

[GASLEAD system architecture](https://github.com/Enoch36Yi/GASLEAD-IC#system-architecture)
