# Theoretical info
All simulations from this level contains epon (43 atoms for each) and DETDA (31 atoms for each) molecules with ratio of 2:1 
timesteps size 0.25 feto-sec with Reaxff force field.
The ".dat" file pattern:
2x first atoms are epons, x last atoms are DETDA with the same pattern-
all O-C legal pairs (C atom that bonded to only one O atom) can be tracked with the same tag pattern.
For example, in Naomi's level3 run XYZ files the pattern is:
for each run contains 2x epons and x DETDA, 0 <= i <= 2x

| O | C |
| --- | --- |
| 22+43i | 18+43i |
| 8+43i | 16+43i |
| 23+43i | 21+43i |
| 15+43i | 19+43i |

and N atoms: 43*2x + 8 + 31j OR 43*2x + 9 + 31j (0 <= j <= x).

To use Naomi's XYZ files for the level3 runs, use the python code ["conv_xyz_to_dat.py"](https://github.com/ofekba/project/blob/master/code/python%20code/conv_xyz_to_dat.py) I wrote.

After 10K timesteps, we checked the following condition to apply the extra potential:

| pair of atoms | min dest | max dest |
| --- | --- | --- |
| O-H | 1.5 | 8.0 |
| H-N | 0.9 | 1.2 |
| N-C | 3.0 | 8.0 |
| C-O | 1.3 | 1.6 |

If those 4 conditions happens, we apply the following potential for 10K timesteps with those parameters:
(the x parameter for F1 values Adjusted to each run) 

| pair of atoms | R12 | F1 | F2 |
| --- | --- | --- | --- |
| O-C | 1.95 | x | 0.5|
| O-H | 1.1 | 2x | 0.75 |
| N-C | 1.5 | 2x | 0.75 |

The results:
//TO DO//



