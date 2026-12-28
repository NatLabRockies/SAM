Latin Hypercube and Monte Carlo sampling for uncertainty quantification software (LHS) and STEPWISE Regression software are open-source software available under the GNU LGPL from:

https://dakota.sandia.gov/content/packages

The Windows CEC degradation worker is stored here as `cec_degradation.exe`.
For macOS, place `cec_degradation_arm64.bin` and/or
`cec_degradation_x86_64.bin` in `Sandia/osx`; for Linux, place
`cec_degradation.bin` in `Sandia/linux`. CMake copies the available Unix
workers into the packaged runtime bin directory. Reconfigure CMake after adding
or removing a worker.
