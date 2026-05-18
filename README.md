CCCC-SSM and FFFF-SSM Mathematica Scripts

This repository provides Mathematica scripts based on the Symplectic Superposition Method (SSM) for analyzing the free vibration characteristics of sandwich plates in thermal environment under general non-Lévy-type boundary conditions:
CCCC-SSM: sandwich plates with four-edge clamped boundary conditions (CCCC);
FFFF-SSM: sandwich plates with four-edge free boundary conditions (FFFF).
The scripts can generate the following outputs:
1.Numerical results of natural frequencies of sandwich plates in thermal environment
2.Corresponding mode shape plots.

Usage
The scripts use a unified function call:
f2[parameter1, parameter2, parameter3]
Running this function returns both the natural frequencies and corresponding mode shapes.
The three input parameters are defined as follows:
parameter1: initial guess for frequency iteration;
parameter2: environmental temperature (must be lower than the critical thermal buckling temperature of the structure);
parameter3: number of series expansion terms.
Users may adjust these parameters according to specific problems to achieve satisfactory convergence and computational accuracy.

Notes
The sandwich plate parameters in the scripts have been preset according to the numerical example presented in the paper to facilitate direct reproduction of the reported results. Users may modify the corresponding parameters according to their specific research requirements.

Citation Requirement
If the codes, algorithms, or results provided in this repository are used in academic research, including but not limited to journal papers, conference papers, dissertations, or other publications, users are requested to cite our corresponding publication to ensure academic traceability and acknowledge the original work.

Disclaimer
This repository is provided for academic research and educational purposes only. Users are responsible for verifying the applicability and accuracy of the codes and computational results for their specific applications.
