# Some suggested calculations

## How do properties of the sheet depend on the location of a N atom?

For various size sheets, loop over all edge positions and substitute carbon with a nitrogen. Add hydrogens to saturate. Optimize the geometry. Properties to examine:

* Change in energy, relative to the carbon only sheet.
* Orbital energy of the HOMO (as a predictor of ionization potential, or IP if they have that as property)
* Orbital energy of the LUMO (as a predictor of electron affinity, or EA if they have that as property)

To visualize this, may be good to use something like line 57 on this site: http://nbviewer.ipython.org/github/jrjohansson/scientific-python-lectures/blob/master/Lecture-4-Matplotlib.ipynb . X and Y would be the position of the atom on the sheet. The color would indicate the properties.

Some open issues:

* What do we do for center of sheet. If just an N, then it will be a radical. Should we consider 2 N's? Add an N-H?

## How far into a sheet do the effects of a nitrogen atom propagate?

Approach 1: Put an N atom at a symmetric location (center of bottom, zig-zag, edge). Compare the energy associated with replacing a C-H with an N, as the sheet grows in both directions (vertical and horizontal). At what size does the change in energy saturate?

Approach 2: In a large sheet, look at the change in atomic charges as C-H goes to N. How far away from the N atom do these differences propagate, and are there any interesting patterns?



