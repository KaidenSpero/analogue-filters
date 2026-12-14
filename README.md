# Analogue Filters, Op-Amp Bandwidth and LCR Resonance

I built RC filters, buffered cascades, a TL072 amplifier and a series LCR circuit on a breadboard, and measured their frequency response with a Moku:Go. Some measurements were taken point by point on its oscilloscope, the rest are full frequency sweeps. The notebook works through each circuit in turn: theory, measurement, and what the differences from theory reveal.

![LCR resonance for five series resistances](figures/lcr_resonance.png)

## How the notebook is laid out

- **Equipment test:** the Moku connected to itself. Its gain is flat to 1 MHz, with a fixed time delay of about 140 ns
- **RC low-pass and high-pass filters:**
  - Hand-measured and swept Bode plots, plus Nyquist plots, against theory
  - The phase corner shows that part of the low-pass filter's 13% shift comes from the components, not just the instrument's amplitude offset
- **Unity-gain buffer and cascaded filters:** buffered stages multiply. Two matched low-pass stages roll off at −38 dB/decade, and a low-pass with a high-pass makes a band-pass filter
- **Amplifier saturation:** why the TL072 clips at 7 V peak to peak on ±5 V supplies
- **Gain-bandwidth:**
  - Gains match 1 + R₂/R₁ to 0.15 dB
  - Gain × bandwidth stays near 2.2 MHz

![Closed-loop gain against bandwidth for six feedback resistors](figures/gain_bandwidth.png)

- **LCR resonance:**
  - Q is measured two ways that agree
  - A fit of 1/Q against resistance gives 560 Ω of hidden damping and the inductance
  - These point to about 0.27 nF of stray capacitance pulling the resonance from 25 kHz down to 18.4 kHz
  - The notch at 80 kHz is likely the inductor's self-resonance

## Data

`data/` holds the Moku frequency-response exports (frequency, gain in dB, phase in degrees).

## Run it

```bash
pip install -r requirements.txt
jupyter notebook analogue_filters.ipynb
```

## About

I'm Kaiden Spero, a physics student at the University of Glasgow. I took these measurements with a lab partner in my third-year Honours lab (October 2026); the analysis and writing are my own. Since then I've automated the readings I originally took by eye and added the explanations for the results I couldn't account for at the time.
