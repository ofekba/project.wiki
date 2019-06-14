### The project main goal
enable to run simulation of reaction between EPON molecule to DETDA molecule in Lammps, base on the research of [this article](https://github.com/ofekba/project/blob/master/attaches/Adri_crosslink_paper_2018.pdf) by applying this extra potential on foursets of C H O N atoms that meets the [conditions](https://github.com/ofekba/project/blob/master/attaches/Adri%20crosslink%20paper%20supporting%20information.pdf).
([ FOR MORE INFORMARION ](https://github.com/ofekba/project/blob/master/Alpha%20Report.pdf))

The potential:

![extra_potential_equals pic](https://github.com/ofekba/project/blob/master/attaches/extra_potential_equals.png)

### The simulation include 4 runs:
1. MIN- minimize the energy
2. NVT- with Berendsen thermostat from 50 to 300 Kelvin
3. NVT- with Berendsen thermostat from 300 to 300 Kelvin to stable the system
4. NVT- with Berendsen thermostat from 300 to 300 Kelvin and check for foursets to apply the extra potential on.

### Each run has those files:
1. in.script - the script code of the run
2. ffield-  force field parameters
3. lmp_control - general settings for the run
4. restart.run / mol.dump - initial position of the atoms in the run. restart file- binary file, result of previous run. dat file- lammps format for initial state of unit cell.
5. for NVT run with bond boost only - Extra_Potential_Parameters.txt - file with the parameters of the extra potential and the pattern of the molecules structure.

### We separated the project into 3 levels:
1. Running the extra potential on small molecules- Epoxy and Ammonia to get one molecule. [FOR MORE INFORMARION](https://github.com/ofekba/project/wiki/Theoretical-info-for-level1).
2. Running the extra potential on the three molecules- two EPON and one DETDA. [FOR MORE INFORMARION](https://github.com/ofekba/project/wiki/Theoretical-info-for-level2).
3. Running the extra potential on of EPON and DETDA molecules with the 4:2, 8:4, 16:8, 32:16, 64:32, 128:64 ratio.
