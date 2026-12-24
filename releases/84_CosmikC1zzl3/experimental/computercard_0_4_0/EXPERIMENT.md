# ComputerCard 0.4.0 experiment

These isolated Core and RAD builds use calibrated Audio In 1 millivolts for pitch, following Cosmik M1N1D. ComputerCard uses approximate defaults when input calibration is unavailable. Unscaled knobs preserve the existing control mapping; Turing output scaling and preset storage formats are unchanged.

Both builds compiled and their experimental UF2 payloads were verified against the compiled binaries. Source inspection confirms the existing preset serialization and control mappings were retained. Hardware testing remains necessary for boot, preset recall and saving, knob pickup, MIDI, and pitch tracking across octaves with and without input calibration. ComputerCard 0.4.0 also changes startup smoothing and input clamping.
