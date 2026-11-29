# Breast Digital Cousin: Towards simulation-guided acceleration of method development

This repository contains the phantoms and sequences necessary to recreate experiments from the article "Breast Digital Cousin: Towards simulation-guided acceleration of method development". 

## **Phantoms**

The phantoms are defined with the BIfTI format [1].
There are breast phantoms for 3T and 7T simulation. Both field-strength phantoms are prepared to be loaded without and with artefacts.
The 3T phantom can include inhomogeneous dB0, inhomogeneous B1+, inhomogeneous B1-.
The 7T phantom can include inhomogeneous B1+ and B1-. 

For each field strength two phantoms are defined: one with 8 slices and one with just one slice, which is the one used in the article.

## **Sequences**

 The sequences are written in the Pulseq .seq format [2]. The supplied sequences are FLASH and TSE sequences with various contrasts:
 - 2D FLASH (soon to be made available):
    - clinical FOV and resolution in-phase, cartesian readout
    - clinical FOV and resolution opposed-phase, cartesian readout
    - CEST FOV and resolution opposed-phase, cartesian readout
    - CEST FOV and resolution, radial readout
 - 2D TSE:
    - in-phase
    - opposed-phase 
    - STIR
    - fatSat
    - AsymEx
    - STIR with asymmetric excitation
    - FatSat with asymmetric excitation

## **Simulation with the Any-Field scanner**

Phantom and sequences can be tested using the Any-Field scanner [3]. Some pre-loaded sequences can be found under these links:
1) [TSE normal](https://mrx-org.github.io/anyfield/?seq_url=https://raw.githubusercontent.com/magdamd/BreastDigitalCousin/refs/heads/main/Sequences/TSE.seq)
2) [TSE STIR](https://mrx-org.github.io/anyfield/?seq_url=https://raw.githubusercontent.com/magdamd/BreastDigitalCousin/refs/heads/main/Sequences/TSE_STIR.seq)
3) [TSE STIR+AsymEx](https://mrx-org.github.io/anyfield/?seq_url=https://raw.githubusercontent.com/magdamd/BreastDigitalCousin/refs/heads/main/Sequences/TSE_STIR_Asym_Ex.seq)

For the anyfield scanner, the phantom can be selected from the Phantom menu as shown below:
<p align="center">
<img width="1774" height="887" alt="grafik" src="https://github.com/user-attachments/assets/17d2ff8c-d7a8-4578-bd84-7b212c4008d7" />
</p>

In the FOV menu, the following setup should be assured in order to match the article simulations, where the effects of slice selection were not considered:
<p align="center">
<img width="256" height="603" alt="grafik" src="https://github.com/user-attachments/assets/a6ef1cf5-754a-4c1f-bf94-62aba720763a" />
</p>

### **Some notes on the use of the Any-Field scanner**

* To simulate with MR-zero there are several configurations that are for the moment kept static in the AnyField scanner and that can differ from the configurations used in the article. This can result in a different result of the simulations shown on the paper. Namely, the following parameters can differ:
    * maximum number of states used in the prepass
    * maximum state energy used in the prepass
    * minimum latent energy used in the mainpass
    * minimum emitted energy used in the mainpass
    * number of subsamples used to discretize the RF pulses
    * resolution of the phantom
* Simulations with motion and dynamic B0 are not supported currently in the Any-Field scanner.
* The phantoms available in the Any-Field scanner can differ from the ones in this repository, namely the sign convention of the fat off-resonance. Because of that the fatSat seq file is not expected to output the same result presented in the paper. In a near future, these differences will be eliminated.

 ## **References**

[1] J. Endres, mrx-org/bifti-phantoms. (May 27, 2026). Python. MRX. Accessed: Jun. 01, 2026. [Online]. Available: https://github.com/mrx-org/bifti-phantoms

[2] K. J. Layton et al., ‘Pulseq: A rapid and hardware-independent pulse sequence prototyping framework’, Magnetic Resonance in Medicine, vol. 77, no. 4, pp. 1544–1552, 2017, doi: 10.1002/mrm.26235.

[3] S. Weinmüller et al., ‘Any-Field Scanner: A Virtual MRI Scanner for Rapid and Realistic Pulseq Sequence Validation in the Browser’, presented at the Acceepted at ESMRMB Annual Congress 2026,



