### The project main goal
enable to run simulation of reaction between EPON molecule to DETDA molecule in Lammps, base on the research of [this article](https://github.com/ofekba/project/blob/master/attaches/Adri_crosslink_paper_2018.pdf) by applying this extra potential on foursets of C H O N atoms that meets the [conditions](https://github.com/ofekba/project/blob/master/attaches/Adri%20crosslink%20paper%20supporting%20information.pdf).
([ FOR MORE INFORMARION ](https://github.com/ofekba/project/blob/master/Alpha%20Report.pdf))

The potential:

// TODO: POTENTIAL EQUALS

### The simulation include 4 runs:
1. MIN- minimize the energy
2. NVT- with Berendsen thermostat from 50 to 300 Kelvin
3. NVT- with Berendsen thermostat from 300 to 300 Kelvin to stable the system
4. NVT- with Berendsen thermostat from 300 to 300 Kelvin and check for foursets to apply the extra potential on.

### We separated the project into 3 levels:
1. Running the extra potential on small molecules- Epoxy and Ammonia to get one molecule. [FOR MORE INFORMARION](https://github.com/ofekba/project/wiki/Theoretical-info-for-level1).
2. Running the extra potential on the three molecules- two EPON and one DETDA. [FOR MORE INFORMARION](https://github.com/ofekba/project/wiki/Theoretical-info-for-level2).
3. Running the extra potential on hundreds of EPON and DETDA molecules with the 2:1 ratio.
