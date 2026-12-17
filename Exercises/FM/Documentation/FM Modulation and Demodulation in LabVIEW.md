# FM Modulation and Demodulation in LabVIEW

## 1. Introduction

Frequency modulation (FM) transmits a message by varying the instantaneous frequency of a carrier wave while its amplitude stays constant. This report documents a LabVIEW implementation of an FM modulator and an FM demodulator and explains how each one works.

## 2. FM theory

An FM signal is

s(t) = Ac · cos( 2π·fc·t + φ(t) ),  where  φ(t) = 2π · Δf · ∫ m(τ) dτ

| Symbol | Meaning |
| --- | --- |
| m(t) | message signal, normalised to the range −1 to +1 |
| fc | carrier frequency (Hz) |
| Δf | frequency deviation (Hz): the largest shift of the instantaneous frequency away from fc |
| Fs | sampling frequency (Hz) |
| Ac | carrier amplitude |

The instantaneous frequency is the derivative of the total phase divided by 2π:

f(t) = fc + Δf · m(t)

So the message appears directly in the frequency, and the phase is the integral of the message. In discrete time, with samples n = 0, 1, 2, …, the integral becomes a running sum:

φ\[n\] = φ\[n−1\] + 2π · Δf · m\[n\] / Fs

s\[n\] = cos( 2π · fc · n / Fs + φ\[n\] )

## 3. FM modulator

### 3.1 Inputs and output

| Input | Meaning |
| --- | --- |
| Message Signal | m\[n\], the signal to transmit |
| Frequency Deviation | Δf in Hz |
| Carrier Frequency | fc in Hz |
| Sampling Frequency | Fs in Hz |

Output: the FM signal s\[n\].

### 3.2 Working

1. **Phase increment.** For each message sample, the increment 2π·Δf·m\[n\]/Fs is computed. It is the phase gained during one sample period when the instantaneous frequency is offset from the carrier by Δf·m\[n\].
2. **Integration with a shift register.** A For Loop runs once per sample. A shift register holds the accumulated phase φ\[n−1\] from the previous iteration. Each iteration adds the new increment to it, giving φ\[n\]. This is the discrete integral of the message.
3. **Carrier phase.** The carrier phase 2π·fc·n/Fs is added to φ\[n\]. The loop counter provides n.
4. **Cosine.** The cosine of the total phase is taken, which gives the constant-amplitude FM signal s\[n\].

## 4. FM demodulator

The demodulator reverses the modulator. The message is contained in the rate of change of the phase, so the phase must be recovered first and then differentiated.

### 4.1 Working

1. **Hilbert transform.** The real FM signal is converted into a complex analytic signal. The analytic signal has the same magnitude as the carrier amplitude and a phase equal to the total phase 2π·fc·n/Fs + φ\[n\].
2. **Complex to Polar.** The analytic signal is split into magnitude and phase. The magnitude is constant for FM, and the phase carries the message.
3. **Unwrap phase.** The phase from step 2 is limited to −π to +π and jumps by 2π whenever it wraps. Unwrapping removes these jumps and gives a continuous phase.
4. **Differentiation with a shift register.** A For Loop with a shift register takes the difference between each unwrapped phase sample and the previous one: Δφ\[n\] = φ\[n\] − φ\[n−1\]. This is the discrete derivative. The shift register holds the previous sample.
5. **Recovering the message.** The phase difference gives the instantaneous frequency f\[n\] = Δφ\[n\] · Fs / (2π). Since f\[n\] = fc + Δf · m\[n\], removing the constant carrier term and dividing by Δf recovers m\[n\].

## 5. Summary

| Stage | Modulator | Demodulator |
| --- | --- | --- |
| Core operation | integrate the message (running sum of phase) | differentiate the phase (difference of samples) |
| Loop element | shift register holds the previous phase | shift register holds the previous phase sample |
| Signal type | real in, real out | real in, complex analytic signal in the middle, real out |
