[Back to Contents](Home).

As an example for modelling magnetic structures, we re-create the theoretical
model of the compound Cu2OSeO3 given by 
[(Luo 2020)](https://doi.org/10.1103/PhysRevB.101.144411)
in this tutorial and calculate its dynamics.

The final model file that is created here can be found under
[data/magnetic_models/Cu2OSeO3.magdyn](https://github.com/ILLGrenoble/takin/blob/master/data/magnetic_models/Cu2OSeO3.magdyn).


## Creating the Model

The 16 copper atoms in the unit cell form four effective tetrahedral clusters with spin 1,
as shown in figure 1 (a), (c), and (d) in [(Luo 2020)](https://doi.org/10.1103/PhysRevB.101.144411).

1. In the first step, the spin sites are created using these steps:
   - In *Takin's* main window select "Tools" -> "Magnetic Dynamics".
   - In the *Magnetic Dynamics* tool select the "Atoms" tab and enter an a site
     with the coordinates (0, 0, 0), and |S| = 1.
   - To generate the other sites, enter the space group #198 P2_13 and click "Generate".


2. Before creating the couplings, it is useful to define a few variables:
   - First, go to the "Variables" tab to enter the coupling constants from table 1
     in [(Luo 2020)](https://doi.org/10.1103/PhysRevB.101.144411)
     (Note that our order of the DMI vector components is changed with respect
     to the paper because of our choice of the reference couplings in the next step.):
     |Variable | Value    |  |Variable | Value    |
     |---------|----------|--|---------|----------|
     |J1       | -0.58    |  |J2       | -0.93    |
     |D1x      | 0.15     |  |D2x      | 0.16     |
     |D1y      | -0.24    |  |D2y      | 0.1      |
     |D1z      | -0.05    |  |D2z      | 0.36     |

   - It is useful to define variables here, because this way they can be
     used as parameters in a resolution-convolution fit.
     If this flexibility is not needed, hard-coding the constants in the
     "Couplings" tab works just as well.


3. Finally, we model the couplings between the sites using the following steps:
   - Go to the "Couplings" tab to generate the interactions between the spin
     sites that are shown in figure 1 (d) of the paper [(Luo 2020)](https://doi.org/10.1103/PhysRevB.101.144411).
   - Enter, for example, an interaction between the site at (0 0.5 0.5)
     and (0.5 0 0.5) using the J1 and D1 constants.
   - Next, enter another interaction between the site at (0 0 0)
     and (0.5 0 0.5) using the J2 and D2 constants.
   - Generate the rest of the couplings by selecting the space group #198 P2_13
     and clicking "Generate".

## Troubleshooting
  - If you get the error "No couplings could be generated" click the "Calculate"
    button first or ensure that "Automatically Calculate" is enabled in
    the "Calculation" menu.
  - If you do not see anything in the dispersion plot, try setting "Max. Weight"
    to a lower value in order to clamp diverging spin-spin correlation factors at (000).


## References
(Luo 2020) [Y. Luo, _et al._, Phys. Rev. B **101**, 144411 (2020), DOI: 10.1103/PhysRevB.101.144411](https://doi.org/10.1103/PhysRevB.101.144411).
