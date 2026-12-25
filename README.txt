EXPERIMENT 5    /    VOLTAGE FOLLOWER USING LM741

1. Extract All to a new folder called Exp5_LM741. Keep the old project separate.
2. In eSim, close the old simulation tab. Use Open Project to open the new
   Exp5_LM741 folder. Select the folder that contains Exp5_LM741.proj.
3. With Exp5_LM741 selected, click the Simulation icon below KiNg on the
   left toolbar. The converted netlist is included. Skip KiNg for this run.
4. Select vin and vout and click Plot. The two curves nearly overlap.
   Use separate plots to see each signal. The PDF shows both traces.

If converting after a schematic edit, check these settings in KiNg.

Analysis > Transient
  Start Time     0    sec
  Step Time     10    us
  Stop Time      5    ms
Enter only the numbers and choose the units in the dropdowns.

Source Details > v1 (sine)
  Offset 0 V, amplitude 1 V, frequency 1000 Hz, delay 0 s, damping 0.
  V2 and V3 already have fixed values of +15 V and -15 V.

Subcircuits > xu1
  If eSim asks for the location of lm_741, browse to the included
  lm_741 subfolder and choose that directory. It has the 8-pin model.
  Click Convert and then Simulation.

The project includes the converter settings in Exp5_LM741_Previous_Values.xml.
A zero Step Time or Stop Time causes the TSTEP error. Correct both fields
before converting. Resimulate alone will rerun the same failed netlist.

Results

The 1 kHz output has an amplitude of 0.99995 V for a 1 V peak input.
Both periods are 1 ms. See Exp5_Results.pdf and Waveforms.csv.
The manual specifies 0 to 5 ms with a maximum step of 10 us.
The LM741, sine input, 10 kilohm load and dual 15 V rails were selected for this run.

Verification

The eSim Analysis and Source tabs were checked headlessly using PyQt5
compatibility imports. The saved fields produced valid timing and source
lines after conversion. Ngspice 44.2 ran both versions and the eSim plot
reader recovered all 508 samples. The Windows desktop was not accessed.

Model source and license

FOSSEE eSim team, IIT Bombay
https://github.com/FOSSEE/eSim/tree/master/library/SubcircuitLibrary/lm_741

lm_741.sub, npn_1.lib and pnp_1.lib are supplied in source form under the
GNU GPL v3. See LICENSE. On 25 December 2026, a local path comment was
removed and the closing parenthesis of each transistor model was marked
as a continuation line. Device parameters and model topology are unchanged.
