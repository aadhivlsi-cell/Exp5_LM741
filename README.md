# LM741 voltage follower in eSim

**23EVC31 · Mixed Signal IC Laboratory · Experiment 5** · [All 7 eSim projects and results](https://github.com/aadhivlsi-cell/Exp3_ADC/blob/main/eSim-Mixed-Signal-IC-Lab.md)

A unity-gain buffer drives a 10 kΩ load from a 1 kHz sine input. The LM741 runs on ±15 V.

[Download project ZIP](https://github.com/aadhivlsi-cell/Exp5_LM741/archive/refs/heads/main.zip) · [Circuit, waveforms and results](Exp5_Results.pdf) · [Simulation data](Waveforms.csv)

## Run the simulation

1. Extract the ZIP. Rename the folder containing `Exp5_LM741.proj` to `Exp5_LM741` so the folder and project names match.
2. In FOSSEE eSim, choose **Open Project** and select that folder.
3. Select the project in the sidebar and click **Simulation**. The Ngspice netlist is ready, so skip KiNg for the first run.
4. Select `vin`, `vout` and click **Plot**.

The traces nearly overlap. Plot them separately and compare their peak amplitudes.

[Editable KiCad schematic](Exp5_LM741.kicad_sch) · [Ngspice netlist](Exp5_LM741.cir.out) · [Setup and model notes](README.txt)

## More eSim experiments

- 3 · [2-bit flash ADC](https://github.com/aadhivlsi-cell/Exp3_ADC)
- 4 · [4-bit binary-weighted DAC](https://github.com/aadhivlsi-cell/Exp4_DAC)
- 6 · [Non-inverting Schmitt trigger](https://github.com/aadhivlsi-cell/Exp6_Schmitt)
- 7 · [Sample and hold circuit](https://github.com/aadhivlsi-cell/Exp7_SampleHold)
- 8 · [Waveform sampling and reconstruction](https://github.com/aadhivlsi-cell/Exp8_Sampling)
- 9 · [PWM LED dimmer](https://github.com/aadhivlsi-cell/Exp9_PWM)
