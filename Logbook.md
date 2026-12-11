Logbook restricted to commits affecting the AROME operational configuration (reverse order with newest event first):

* commit [f1db542e](https://github.com/UMR-CNRM/PHYEX/commit/f1db542e0084eecf6351e8a71fbc28e20e519b7d) (December 2026) replaces 'division by metrics' by 'multiplication by inverse metrics' in the turbulence scheme
* [Inclusion of ```IF(LSNOW_T)``` block](https://github.com/UMR-CNRM/PHYEX/commit/ce58e6cc727b96482e94d06c2ef9e502dcf4ff49#diff-4211e18aed42d2f02ad2fee5dc259011db4c32d6b840eada150a55749c87f05bR772-R775) induces a change in result with ifort (even with ```LSNOW_T=.FALSE.```)
* Correction in dynamic production of TKE changes results in all IAL, mesonh configurations and testprogs/turb (commit [5940866d](https://github.com/UMR-CNRM/PHYEX/commit/5940866d7b3846f07e695f9be7d5f8a822c701ef))
* Code of CY50T1 merged [in the master branch](https://github.com/UMR-CNRM/PHYEX/commit/ce3f7db1dca6be79ae8b06d697c487b7e9fbe318)
* Code of [CY50T1](https://github.com/ACCORD-NWP/IAL/releases/tag/CY50T1) received in [PHYEX](https://github.com/UMR-CNRM/PHYEX/commit/741656f868f15c142f127cf8299cc54535e7a6f5)
* Version [v0.8.0 (14 March 2025)](https://github.com/UMR-CNRM/PHYEX/commit/53fe0338b650cfe707f89f0545a730483d89bde8) used to build a [PR](https://github.com/ACCORD-NWP/IAL/pull/402) on IAL
* The results obtained with the testprogs changed on NEC without understanding the reason, somewhere before [0baa1986](https://github.com/UMR-CNRM/PHYEX/commit/0baa1986c82156b537a02de9040af577a7f28e05)
* [Integration of the PR from IAL with a change of IAL reference cycle (49t2) for PHYEX](https://github.com/UMR-CNRM/PHYEX/commit/37782d50fbbc484976a777fc9494b6f93b88c4ca)
* [2 BF in mode_compute_updraft.F90 (22 January 2025)](https://github.com/UMR-CNRM/PHYEX/commit/cae70d57548f8906e449070fa04a2c1e26600143): **BREAKS REPRODUCIBILITY**
* Version [v0.6.2 (29 June 2023)](https://github.com/UMR-CNRM/PHYEX/commit/474b5167fd9daac1cb95657fac32a470aa75e5cf) used to build a PR on IAL