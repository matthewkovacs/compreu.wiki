![](https://github.com/matthewkovacs/compreu/blob/master/sheet.png)

# Goals
The immediate goal of this project would be to estimate trends of electron density of nitrogen across graphene sheets, with the focus of assessing the compound’s ability to catalyze reverse combustion.  These polycyclic graphene compounds have shown affinity for CO2 but their ability to catalyze reverse combustion reactions, which will  consume CO2 and produce hydrocarbon fuels, has yet to be evidenced.  Previous experiments have shown the ability of pyrimidine to react with carbon dioxide in solution to produce formaldehyde.  

The self-consistent field energy, as well as HOMO & LUMO energies, are being calculated for nitrogen substitutions along the zig-zag edge using am1 & DFT basis sets across variously sized sheets.  The quantum chemistry program ORCA is utilized to run these calculations.  The associations of HOMO energy and ionization potential, as well as LUMO energy and electron affinity, make these energies of particular importance.

Models are being created to observe the energies and geometries of the unbound lone pair electrons of nitrogen when localized in such graphene compounds.  This is accomplished by ORCA single point energy calculations across sheets that have single nitrogen substitutions across all possible positions, calculated independently.

The ultimate goal of these calculations is to gain insight into the design of carbon nanofiber based methods for converting greenhouse gases into hydrocarbon fuels.

## Data
Preliminary Calculations using NWChem:

Density functional theory based single point energy calculations run by NWChem using B3LYP theory with 6-31G(d) basis and closed shell multiplicity of 1 assumptions, produced a total DFT energy of -2730.329563364568 Ha, exchange-correlation energy of -393.117967885533 Ha, Nuclear repulsion energy of 9710.099848810352 Ha, coulomb energy of 10993.192392458450 Ha, and one electron energy of -23040.503836747837 Ha.  However, the NWChem calculation ran through 30 iterations without convergence and was terminated at the end of the thirtieth iteration with the above results.  

Self-consistent field methods were also employed by Gaussian 09.  Gaussian reported a value of -2730.32983435 A.U. after 27 cycles.  An AM1 calculation was run by Ampac on the molecule above with the results of -9482.482466 eV or-348.4748184 Ha total energy, 6.864347 eV or 0.2522601 Ha ionization potential, and 3.716234 eV or 0.1365691 Ha HOMO-LUMO gap, after 53 SCF calculations.
A series of Ampac calculation were performed on a sixty atom graphene sheet where each carbon atom was individually substituted for a nitrogen.  A second series of energy calculations were run where the C-26 atom was substituted for a nitrogen and all other carbons were converted to nitrogens individually.  The results of the calculations are described below, along with an index map of the carbon positions along the graphene sheet.
A Pearson correlation between molecular energy and nitrogen position showed no correlation.  



Current Data Calculated by ORCA:

Example 3x3 nitrogenated graphene sheet
![](https://github.com/matthewkovacs/compreu/blob/master/3x3_example.png)

Associated LUMO energy scatter plot
![](https://github.com/matthewkovacs/compreu/blob/master/3x3_energymap_example.png)

Results of ORCA calculations are visible in the (sheet dimensions)_edge_results.txt file for calculated SCF, HOMO, & LUMO energies.  Scatter plots, such as the one displayed above, were generated per sheet for each of the three calculated energies.  Each grey element on the plot represents a carbon atom, while the non-grey elements represent substituted nitrogen locations.  The calculated sheet was fully saturated, but hydrogen atom elements were ignored for the sake of clarity on these plots.  The colorbar to the right describes the energy values relative to each other and was calculated by using the equation:  

(e-value * minimum e-value) / (maximum e-value * minimum e-value)

where e-value is the difference between nitrogenated sheet energy minus all carbon sheet energy.  The axes represent the X & Z cartesian coordinates in angstroms for the atom positions on the sheet.

The visualization through scatter plots allows for sheet energy trends to be visualized, if they exits.

[Google Drive](https://drive.google.com/folderview?id=0B-InfGcJ40AtY3ZuWjBMOTNXajQ&usp=sharing) directory that houses current and past data files of importance.