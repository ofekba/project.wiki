# Theoretical info
The simulation is running for 12,000 timesteps size 0.25 feto-sec with Reaxff force field on the following xyz file:

//TODO ADD XYZ FILE



After 1000 timesteps, we checked the following condition to apply the extra potential on 2 different foursets one after the other.

| pair of atoms | min dest | max dest |
| --- | --- | --- |
| O-H | 1.3 | 8.0 |
| H-N | 0.8 | 1.3 |
| N-C | 3.0 | 8.0 |
| C-O | 0.9 | 2.2 |

If those 4 conditions happens, we apply the following potential for 4000 timesteps:

//photo equals potential

with those parameters:

| pair of atoms | R12 | F1 | F2 |
| --- | --- | --- | --- |
| O-C | 3.0 | 70 | 0.5|
| O-H | 1.0 | 140 | 1.0 |
| N-C | 1.5 | 140 | 1.0 |

The results:
//photo of graphs and visualizition



