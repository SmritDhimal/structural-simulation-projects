# Fatigue Life Verification with Abaqus and fe-safe

In this project I reproduced Altair's fatigue verification problem **OS-V: 0900** using **Abaqus** for the stress analysis and **fe-safe** for the fatigue life. The part is a notched RQC-100 steel plate (152.4 × 127 mm, 9.5 mm thick), loaded through two groups of holes with one fully reversed load cycle. The critical point is the root of a keyhole notch.

I modelled the plate in Abaqus with S4R shell elements, distributing couplings to the holes (the equivalent of the benchmark's RBE3 elements), one fixed reference point and a 1150 N load. fe-safe then scaled those stresses by 14.1332 and calculated the life with a von Mises stress-life method and an S-N curve I built from the benchmark's Basquin parameters.

With the 1 mm mesh, fe-safe predicts **150,159 cycles**, within **1.1 %** of the OptiStruct benchmark (151,881 cycles). I reproduced every fe-safe life by hand to within 0.0002 %, and traced the small remaining difference to a slightly higher notch stress and rounding of the S-N curve.

I also ran six meshes and saw a clear discrepancy between them: a finer notch mesh raises the stress by about 12 % and cuts the life by up to 79 %, because fatigue life is very sensitive to stress. I did not explore this further, since the aim of the project was to match the benchmark result, which the 1 mm mesh does. Refining the notch until the stress converges would be the natural next step.

The report and an input/output summary are in `docs/` and result figures are included in `figures/`. The original Abaqus and fe-safe files (about 400 MB) are not included.

**Software:** Abaqus/CAE and Abaqus/Standard 2022 · fe-safe 2022

**Reference:** Altair Engineering, [*OS-V: 0900 Constant Amplitude Stress-Life Analysis*](https://help.altair.com/hwsolvers/os/topics/solvers/os/constant_amplitude_stress_life_analysis_verification_r.htm), OptiStruct Verification Problems.