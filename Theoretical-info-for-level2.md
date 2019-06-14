# Theoretical info
The simulation is running for 12,000 timesteps size 0.25 feto-sec with Reaxff force field on the .dat file that contains epon and DETDA in ratio 2:1 with no PBC.
only C that bonded to **one** O atom and H atoms can be in the fourset to apply the potential on, so the optional O-C pairs are: 103-102, 99-94, 59-60, 116-113.




After 1000 timesteps, we checked the following condition to apply the extra potential on fourset that has been chose randomly from all of the legal options.

| pair of atoms | min dest | max dest |
| --- | --- | --- |
| O-H | 1.3 | 8.0 |
| H-N | 0.8 | 1.3 |
| N-C | 3.0 | 8.0 |
| C-O | 0.9 | 2.2 |

If those 4 conditions happens, we apply the potential for 5000 timesteps with those parameters:

| pair of atoms | R12 | F1 | F2 |
| --- | --- | --- | --- |
| O-C | 3.0 | 10.5 | 0.5|
| O-H | 1.0 | 21 | 1.0 |
| N-C | 1.5 | 21 | 1.0 |

The results:
[PDF file](https://github.com/ofekba/project/blob/master/results/LEVEL2_results.pdf) that describe the run, the parameters and the results include the species.out file and visualization of impotent timesteps during the run.




