# Chirp-Based Binary Message Decoder in LabVIEW
**Technical documentation · DSP internship task**

## Contents
1. Overview
2. Signal specification
3. Theory of operation
4. System architecture
5. Module reference
6. Running the decoder
7. Results
8. Troubleshooting
9. Limitations and suggested improvements
10. List of figures

## 1. Overview
The system recovers a 144-bit message from a two-channel I/Q recording (`Chirp_IQ_Fs48KHz.wav`) and converts it to ASCII text. The whole chain is implemented in NI LabVIEW. Each bit is one 50 ms linear frequency-modulated (chirp) symbol: an up-chirp is 1 and a down-chirp is 0. The 8-bit characters are sent MSB first and form an Amazon claim code.

## 2. Signal specification
| Parameter | Symbol | Value |
|---|---|---|
| Sampling frequency | $F_s$ | 48 kHz |
| Sample interval | $T_s$ | 20.83 µs |
| Chirp bandwidth | $B$ | 12 kHz (−6 kHz to +6 kHz) |
| Symbol duration | $T$ | 50 ms |
| Samples per symbol | $N$ | 2400 |
| Chirp slope | $k=B/T$ | 240,000 Hz/s |
| Time-bandwidth product | $BT$ | 600 |
| Bit rate | $1/T$ | 20 bit/s |
| Message length | | 144 bits = 18 characters |
| Record length | | 345,600 samples = 7.2 s |
| Channel mapping | | channel 0 = I (real), channel 1 = Q (imaginary) |

A complex signal is needed because the sweep covers negative and positive frequencies, which a real signal cannot tell apart.

## 3. Theory of operation
### 3.1 Received signal
$$x[n] = I[n] + jQ[n]$$

### 3.2 Reference chirps
The time axis is centred on the symbol:

$$t_i = (i+1)T_s - \frac{T}{2},\qquad i = 0,\dots,N-1$$

$$s_1[i] = e^{+j\pi k t_i^2},\qquad s_0[i] = e^{-j\pi k t_i^2} = s_1^*[i]$$

The instantaneous frequency of $s_1$ is $+kt$ (rising) and that of $s_0$ is $-kt$ (falling).

### 3.3 Matched filtering
$$h_b[n] = s_b^*[N-1-n],\qquad d_b = x * h_b,\qquad b\in\{0,1\}$$

A matched filter maximises output SNR for a known pulse in white noise. Its output peaks when the whole symbol has entered the filter, at the last sample of that symbol. The convolution is computed in the frequency domain and truncated to the input length.

### 3.4 Bit decision
$$m_k = \text{offset} + (N-1) + kN,\qquad \hat b_k = \begin{cases}1 & |d_1[m_k]| > |d_0[m_k]|\\ 0 & \text{otherwise}\end{cases}$$

Comparing magnitudes makes the decision independent of a constant carrier phase and of overall amplitude.

### 3.5 Separation between the two symbols
For ideal, aligned, noise-free symbols, a numerical evaluation of the references above gives a matched response of 2400 and a mismatched response of 69, a ratio of 30.9 dB. This is a property of the waveform design, not a measurement of the recording.

## 4. System architecture
```mermaid
flowchart LR
    A[WAV file] --> B[Read_IQ_WAV]
    C[Generate_Chirp_Refs] --> D[Make_MF_Coeffs ×2]
    B -->|rx_complex| E[Matched_Filter_Bank]
    B -->|Fs| C
    D -->|bit0_mf, bit1_mf| E
    E -->|d0, d1| F[Detect_Bits]
    F -->|144 bits| G[Bits_To_Text]
    G --> H[Decoded Text]
    classDef io fill:#e3f2fd,stroke:#1565c0,color:#000
    classDef dsp fill:#fff3e0,stroke:#ef6c00,color:#000
    classDef dec fill:#e8f5e9,stroke:#2e7d32,color:#000
    class A,B,H io
    class C,D,E dsp
    class F,G dec
```
*Blue: input/output. Orange: signal processing. Green: decision and decoding.*

`Main_Chirp.vi` only chains the SubVIs. It has no loops or graphs, and data dependency sets the execution order.

## 5. Module reference
### 5.1 Main_Chirp.vi
| Control / indicator | Direction | Type | Value used / meaning |
|---|---|---|---|
| WAV Path | In | Path | Location of the I/Q file |
| Bandwidth (Hz) | In | DBL | 12000 |
| Pulse width (s) | In | DBL | 0.05 |
| Number of bits | In | I32 | 144 |
| Start Offset | In | I32 | 0 samples |
| Decoded Text | Out | String | Recovered message |
| Num Chars | Out | I32 | 18 |
| Text Valid | Out | Boolean | Passes the check in 5.7 |

The constant 8 wired to `Bits Per Char` sets the character width.

![Figure 1: Main_Chirp.vi: front panel](images/fig01_main_front_panel.png)

*Figure 1: Main_Chirp.vi: front panel*

![Figure 2: Main_Chirp.vi: block diagram](images/fig02_main_block_diagram.png)

*Figure 2: Main_Chirp.vi: block diagram*

### 5.2 Read_IQ_WAV.vi
**Purpose:** reads the file and builds the complex received signal.

| Input | Outputs |
|---|---|
| WAV Path | rx_complex (CDB array), Sampling freq (DBL), Num of channels, Num of Samples, I and Q graphs |

**Operation:** `Sound File Info` supplies the sample rate and channel count. `Sound File Read Simple` returns one waveform per channel. Elements 0 and 1 are indexed, their Y arrays extracted and combined with `Re/Im To Complex`.

![Figure 3: Read_IQ_WAV.vi: front panel](images/fig03_read_iq_wav_front_panel.png)

*Figure 3: Read_IQ_WAV.vi: front panel*

![Figure 4: Read_IQ_WAV.vi: block diagram](images/fig04_read_iq_wav_block_diagram.png)

*Figure 4: Read_IQ_WAV.vi: block diagram*

### 5.3 Generate_Chirp_Refs.vi
**Purpose:** creates the up-chirp and down-chirp references.

| Inputs | Outputs |
|---|---|
| Fs, Bandwidth, Pulse Width | Bit1_ref, Bit0_ref (CDB, 2400 samples), Samples per Symbol, Slope, Ts |

**Operation:** a For Loop of $F_s T$ iterations builds $t_i$. The phase $\theta = \pi k t^2$ feeds `Cosine` and `Sine`, which form Bit1_ref. `Complex Conjugate` gives Bit0_ref.

![Figure 5: Generate_Chirp_Refs.vi: front panel](images/fig05_generate_chirp_refs_front_panel.png)

*Figure 5: Generate_Chirp_Refs.vi: front panel*

![Figure 6: Generate_Chirp_Refs.vi: block diagram](images/fig06_generate_chirp_refs_block_diagram.png)

*Figure 6: Generate_Chirp_Refs.vi: block diagram*

### 5.4 Make_MF_Coeffs.vi
**Purpose:** converts a reference into matched-filter coefficients. It is called once per reference.

| Input | Outputs |
|---|---|
| Reference Signal (CDB) | MF Coefficients (CDB), Filter Length (I32) |

**Operation:** `Reverse 1D Array` then `Complex Conjugate`.

![Figure 7: Make_MF_Coeffs.vi: front panel](images/fig07_make_mf_coeffs_front_panel.png)

*Figure 7: Make_MF_Coeffs.vi: front panel*

![Figure 8: Make_MF_Coeffs.vi: block diagram](images/fig08_make_mf_coeffs_block_diagram.png)

*Figure 8: Make_MF_Coeffs.vi: block diagram*

### 5.5 Matched_Filter_Bank.vi
**Purpose:** filters the received signal with both matched filters.

| Inputs | Outputs |
|---|---|
| rx_complex, bit0_mf, bit1_mf | d0, d1 (CDB, same length as rx_complex) |

**Operation:** two `Convolution` VIs set to *frequency domain*, each followed by `Array Subset` from index 0 with the input length. This corresponds to MATLAB `fftfilt`.

![Figure 9: Matched_Filter_Bank.vi: front panel](images/fig09_matched_filter_bank_front_panel.png)

*Figure 9: Matched_Filter_Bank.vi: front panel*

![Figure 10: Matched_Filter_Bank.vi: block diagram](images/fig10_matched_filter_bank_block_diagram.png)

*Figure 10: Matched_Filter_Bank.vi: block diagram*

### 5.6 Detect_Bits.vi
**Purpose:** makes one decision per symbol.

| Inputs | Outputs |
|---|---|
| d0, d1, Samples Per Symbol, Number of Bits, Start Offset | Bits (Boolean array), Peak0, Peak1 (DBL arrays) |

**Operation:** magnitudes are taken before the loop. Each iteration indexes both at $m_k$ (2399, 4799, 7199, … for zero offset) and applies `Greater?`.

![Figure 11: Detect_Bits.vi: front panel](images/fig11_detect_bits_front_panel.png)

*Figure 11: Detect_Bits.vi: front panel*

![Figure 12: Detect_Bits.vi: block diagram](images/fig12_detect_bits_block_diagram.png)

*Figure 12: Detect_Bits.vi: block diagram*

### 5.7 Bits_To_Text.vi
**Purpose:** packs bits into bytes and converts them to text.

| Inputs | Outputs |
|---|---|
| Bits, Bits Per Char | Text, Byte Values (U8), Num Chars, Text Valid |

**Operation:**
- `Quotient & Remainder` finds the number of whole characters and any leftover bits.
- `Reshape Array` arranges the bits as characters × 8.
- Each row is reversed, because `Boolean Array To Number` treats element 0 as the LSB.
- The values become U8 and then a string through `Byte Array To String`.
- **Text Valid** is true only if there are no leftover bits and every byte lies from 10 to 126.

![Figure 13: Bits_To_Text.vi: front panel](images/fig13_bits_to_text_front_panel.png)

*Figure 13: Bits_To_Text.vi: front panel*

![Figure 14: Bits_To_Text.vi: block diagram](images/fig14_bits_to_text_block_diagram.png)

*Figure 14: Bits_To_Text.vi: block diagram*

## 6. Running the decoder
1. Open `Main_Chirp.vi` with all SubVIs on its search path.
2. Select `Chirp_IQ_Fs48KHz.wav` in **WAV Path**.
3. Set Bandwidth = 12000, Pulse width = 0.05, Number of bits = 144 and Start Offset = 0.
4. Run the VI once.
5. Check that **Num Chars** is 18 and **Text Valid** is lit, then read **Decoded Text**.

## 7. Results
The VI returns **AS8J-RJ873S-J2VAK** followed by one line feed (value 10): 18 bytes in total, with Text Valid lit. The line feed is not visible in the text indicator.

![Figure 15: Main_Chirp.vi: front panel after execution](images/fig15_result_decoded_output.png)

*Figure 15: Main_Chirp.vi: front panel after execution*

### 7.1 Byte-level breakdown
| Char index | Bit positions | Bits (MSB first) | Decimal | Hex | ASCII |
|---|---|---|---|---|---|
| 0 | 0–7 | `01000001` | 65 | 0x41 | A |
| 1 | 8–15 | `01010011` | 83 | 0x53 | S |
| 2 | 16–23 | `00111000` | 56 | 0x38 | 8 |
| 3 | 24–31 | `01001010` | 74 | 0x4A | J |
| 4 | 32–39 | `00101101` | 45 | 0x2D | - |
| 5 | 40–47 | `01010010` | 82 | 0x52 | R |
| 6 | 48–55 | `01001010` | 74 | 0x4A | J |
| 7 | 56–63 | `00111000` | 56 | 0x38 | 8 |
| 8 | 64–71 | `00110111` | 55 | 0x37 | 7 |
| 9 | 72–79 | `00110011` | 51 | 0x33 | 3 |
| 10 | 80–87 | `01010011` | 83 | 0x53 | S |
| 11 | 88–95 | `00101101` | 45 | 0x2D | - |
| 12 | 96–103 | `01001010` | 74 | 0x4A | J |
| 13 | 104–111 | `00110010` | 50 | 0x32 | 2 |
| 14 | 112–119 | `01010110` | 86 | 0x56 | V |
| 15 | 120–127 | `01000001` | 65 | 0x41 | A |
| 16 | 128–135 | `01001011` | 75 | 0x4B | K |
| 17 | 136–143 | `00001010` | 10 | 0x0A | LF |

## 8. Troubleshooting
| Symptom | Likely cause | Check |
|---|---|---|
| Unreadable text | Bit order or symbol timing wrong | Row reversal in Bits_To_Text; Start Offset |
| Every bit inverted | References or I/Q channels swapped | Wiring of bit0_mf / bit1_mf; channel indices |
| Peak0 and Peak1 nearly equal | Wrong slope or sampling instant | Bandwidth, pulse width, Fs |
| Final bit wrong with a positive offset | Last index falls beyond the filter output | Keep offset + 345,599 within the array, or pad the output |

## 9. Limitations and suggested improvements
These are proposals and are not implemented in the current VIs.

- **Timing:** symbol alignment relies on a manual Start Offset. A preamble or peak search would automate it.
- **Confidence:** Peak0 and Peak1 are computed but unused in the main VI. Plotting their ratio per bit would show the decision margin.
- **Robustness:** no carrier-frequency or sample-clock offset correction is applied, and there is no error detection or correction.
- **Error handling:** the diagrams show no error cluster chain. Adding one would report a missing or mono file clearly.
- **Front panel:** the *Pulsewidth(s)* label is clipped on the main panel; resize it.

## 10. List of figures
- Figure 1: Main_Chirp.vi: front panel (`fig01_main_front_panel.png`)
- Figure 2: Main_Chirp.vi: block diagram (`fig02_main_block_diagram.png`)
- Figure 3: Read_IQ_WAV.vi: front panel (`fig03_read_iq_wav_front_panel.png`)
- Figure 4: Read_IQ_WAV.vi: block diagram (`fig04_read_iq_wav_block_diagram.png`)
- Figure 5: Generate_Chirp_Refs.vi: front panel (`fig05_generate_chirp_refs_front_panel.png`)
- Figure 6: Generate_Chirp_Refs.vi: block diagram (`fig06_generate_chirp_refs_block_diagram.png`)
- Figure 7: Make_MF_Coeffs.vi: front panel (`fig07_make_mf_coeffs_front_panel.png`)
- Figure 8: Make_MF_Coeffs.vi: block diagram (`fig08_make_mf_coeffs_block_diagram.png`)
- Figure 9: Matched_Filter_Bank.vi: front panel (`fig09_matched_filter_bank_front_panel.png`)
- Figure 10: Matched_Filter_Bank.vi: block diagram (`fig10_matched_filter_bank_block_diagram.png`)
- Figure 11: Detect_Bits.vi: front panel (`fig11_detect_bits_front_panel.png`)
- Figure 12: Detect_Bits.vi: block diagram (`fig12_detect_bits_block_diagram.png`)
- Figure 13: Bits_To_Text.vi: front panel (`fig13_bits_to_text_front_panel.png`)
- Figure 14: Bits_To_Text.vi: block diagram (`fig14_bits_to_text_block_diagram.png`)
- Figure 15: Main_Chirp.vi: front panel after execution (`fig15_result_decoded_output.png`)
