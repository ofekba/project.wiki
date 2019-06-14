# Theoretical info
The simulation is running for 5000 timesteps size 0.25 feto-sec with Reaxff force field on the following atoms:

| INDEX | TAG | TYPE | TYPE NUMBER |
| --- | --- | --- | --- |
|1|1|4|N|
|2|1|2|H|
|3|1|2|H|
|4|1|2|H|
|5|1|1|C|
|6|1|1|C|
|7|1|3|O|
|8|1|2|H|
|9|1|2|H|
|10|1|2|H|
|11|1|2|H|

After 1000 timesteps, we checked the following condition to apply the extra potential:

| pair of atoms | min dest | max dest |
| --- | --- | --- |
| O-H | 1.5 | 8.0 |
| H-N | 0.9 | 1.2 |
| N-C | 3.0 | 8.0 |
| C-O | 1.3 | 1.6 |

If those 4 conditions happens, we apply the following potential for 3000 timesteps:
//photo equals potential

with those parameters:

| pair of atoms | R12 | F1 | F2 |
| --- | --- | --- | --- |
| O-C | 1.95 | 20 | 0.5|
| O-H | 1.1 | 100 | 0.75 |
| N-C | 1.5 | 120 | 0.75 |


The results:
(PDF file)[https://github.com/ofekba/project/blob/master/results/LEVEL1_results.pdf] that describe the run, the parameters and the results include the species.out file and visualization of impotent timesteps during the run.



