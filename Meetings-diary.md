# Meetings diary
Documentation of project progress and meetings.

## #1 - 8.10.18 
First meeting- project description, workspace and relevant Chemical terms. Theoretical information on the project (The molecule to be simulated and the connection to ReaxFF force fields).
#### TODO:
1. Download Lammps (the workspace) on windows and run a simple simulation. download a GUI (Ovito)
2. Reading the article which the project is based on.

## #2 - 31.10.18 
Running 4 simulations on Lammps, using Ovito GUI for the dump files.
#### TODO:
1. Study the syntax of Lammps input file.
2. Run the 4 relevant simulations. 

## #3 - 11.11.18 
Understanding the four running files that are required for simulation- the chemical processes occurred and the desired results.
#### TODO:
1. Install Linux on my computer as OS
2. Try to write my own fix class & run the code.

## #4 - 26.11.18
Planning the algorithm that using the bond list to check for a chemical bonds between N,O,H,C atoms
#### TODO:
1. Get to know Lammps source code,the classes hierarchy, and the code of the classes of bond/neigh lists
2. Extracting information from the bond file generated in the NVT run to build a list of bonds between atoms.

## #5 - 2.12.18
We went over the theoretical algorithm in the article and the supplementary Information on the ReaxFF Force Field (in the appendix to the article)
#### TODO:
1. Write a code that checks if there are the 4 excepted chemical bond between 4 atoms (N, O, H, C) in the neigh list
2. Build (compilation) Lammps with my additional code and run the NVT input code.

## #6 - 16.12.18
working on the project proposal, choosing the correct force parameters from the article used to compute the potential

#### TODO:
1. Finish writing and submit the project proposal.
2. Try to change the position of the atoms on the restart file to create the trigger event to add the potential
3. Continue writing the code and find lammps function that add the wanted potential with the force parameters from the article OR write a function that do it.

## #7 - 23.12.18
start planning the potential code, using pair_style template. base on pair_lj_cut.cpp, pair_lj_cut.h.

#### TODO:
1. fixing the code of fix_reaxc_ofek.cpp, figure out what "guest atoms" is and their effect on the number of iterations.
2. writing pair_style code for the potential we use.


## #8 - 30.12.18
went over the potential code and the potential equations, plan how to apply the potential on the 4 atoms. 

#### TODO:
1. finish and compile the potential code. run it on the NVT run
2. check the added forces that the potential calculate.
2. write a code in the "fix_reaxc_ofek.cpp" that sending a list of groups of 4 atoms that meets the predefined conditions to the potential, and apply the potential on them.
3. write an input file to test it with simple case of 4 atoms that meets the predefined conditions, apply the potential on them and check the results.

## #9 - 6.1.19
sending mail to lammps figure out what is the best option to add the potential.

#### TODO:
1. add the potential to the right pait_reax.cpp code with flag that counts number of timesteps until 10,000 and reset every time we re-add the potential.
2. add the potential code to lammps and compile
3. run from the fix code the potential code

## #10 - 13.1.19
check the forces calculated, run the simulation dump files on OVITO to check the results

#### TODO:
1. check the distance
2. follow the distances between N-C, O-H, O-C pairs
3. fix the code to improve the results

## #11 - 20.1.19 - meeting with Tamar Raz and Yehuda Hassin
Run the simulation dump files on OVITO to check the if the reaction happens, check the units corrections. Went over the article and change the F1 force parameters to fix the results. Reduce the number of timesteps that we run the potential to 2000 to avoid the escape of H atoms.

#### TODO:
1. Run the dump files in Ovito with the bonds connections 
2. follow the distances between N-C, O-H, O-C pairs and the bonds of each atom at the initialize state. write a python code that follows those distances and print a Graph for each pair of atoms in time.
3. figure out which H atom is escape the box of the simulation and why.
4. calculate the added energy, check if the law of Conservation of Energy exist in the system.

## #12 - 27.1.19 - meeting with Tamar Raz, Naomi Rom, Ronnie and Yehuda Hassin
Meeting with the material engineering student and Naomi Marom. We went over the simulation results with the extra potential and the energy calculations correction. 
then, we planed the next step: running the simulation with 2 bigger molecules, to find 2 foursets and apply on them the extra potential.
we also talked about the last step- build a parallel code that can handle with duplication of them to million molecules and run the simulation on them with low run time.

#### TODO:
1. Add the calculation of the energy to the thermo file and the system. 
2. Write a python code that create graph of added Energy as a function of time, and check this graph and the atom's distances Graph for each F1 values, and sent it to Tamar Raz, Yehuda Hassin and Naomi Marom. then, choose F1 value.
3. write a python code that convert XYZ file with extra information to .DAT file, and use it to convert the XYZ file that Naomi sent with the 2 big molecules to .DAT file that lammps use.
4. apply the extra potential on the new four-sets

## #13 - 3.2.19
Choose correct F1 values.
talk about the alpha report.
plan the next step code- going over specific atoms instead of all the atom's list. to find 2 four-sets from 16 option of Suspicious quartets of N-H-C-O atoms. add this code as separated function to the fix_checkFourset code and validate that the potential code on pair_reax works.

#### TODO:
1. write a python code that convert XYZ file with extra information to .DAT file, and use it to convert the XYZ file that Naomi sent with the 2 big molecules to .DAT file that lammps use.
2. apply the extra potential on the new four-sets
3. work on the Alpha report.

## #14 - 17.2.19
working on Alpha Report

## #15 - 24.2.19
Meeting with Tamar Raz & Yehuda Hassin
going over the new running over the bigger 2 molecules. fix values, fix the flow of the run.
add 2 new run to make the system more stable.

#### TODO:
1. fix the code to find 2 foursets with different N atom
2. fix the python code
3. de-bug the potential results.

## #16 - 3.3.19
going over the energy and the distance Graphs. fix the code. check if the reaction happened.

#### TODO:
1. fix the python code
2. check the energy calculations

## #17 - 10.3.19 -meeting with Tamar Raz and Yehuda Hassin
fix all the runs, check if the previous runs gives equilibration. separate the NVT run into 3 different runs. then check it the reaction did happened in a run of 20,000 timesteps. send the graphs to Naomi.

#### TODO:
1. create potential energy& total energy graphs based on the thermo file.
2. send mail to Naomi with the current graphs with the change of F1 parameter.

## #18 - 17.3.19
planning the next step- going parallel.

#### TODO:
1. allow reading the force parameters from external file.
2. check the parallel structs of Lammps.
3. start using Lammps far-neighbors list for the check-foursets.

## #19 - 24.3.19
return back to the first level to make sure the right result received- the two little molecule become one.

#### TODO:
1. sending Naomi new results of successful cross linking process.
2. add code that create pressure and temperature graphs
3. download Matlab
4. running Matlab code that convert dump file into xyz file and run the "molviewer" command to visualize the dump file and draw the results of the simulation

## #19 - 7.4.19
try to fix the level2 results- the reaction succeed but it's breaking the molecule into 4 pieces instead of one-too much power.

#### TODO:
1. using material studio to draw the dump file/xyz files with the right initial terms. 
2. changing the F1 parameter until getting the right results.

## #20 - Phone call from Naomi Rom - 15.4.19
To figure out why the system blows with low parameters values, I called Naomi to went over the process and the parameters. Then I found a bug-the Coordinates of the atoms who cross the unit cell boundaries in the DUMP files (used for visualization) are different from the coordinates in the LAMMPS simulation, what makes the distance's calculation to be wrong in the visualization. that happens because LAMMPS declare the unit cell as periodic.

#### TODO:
fix the bug so the coordinates in the dump file match the coordinates in the LAMMPS simulation.

#### THE SOLUTION:
The boundaries of the unit cell can't be increased because it changes the density of the atoms and thus changes the composition of the molecules incorrectly. so I tried using LAMMPS in files code to made the boundaries as walls and non-periodic to prevent atoms to cross them-but it's a wrong approach for reality process.
Trying to find in the code the dump's coordinates and use them to calculate the distance-wrong approach.
Naomi sent me a new XYZ file with no PBC- non-periodic boundaries conditions. I run it and fix the parameters and got a reaction-the cross linking process succeed!

## #21 - 28.4.19
planning the next step- fix the run-time of the NVT run for bigger XYZ files with more molecules. asking Naomi to write new XYZ files with different rates of molecules (2:4, 4:8, ... , 32:64).
using OMP (open-MP library) to make the code to support in multi-threading by CPU
using LAMMPS KOKKOS extension to make the code to support in multi-threading by GPU

#### TODO:
1. Ask Naomi for new XYZ files with the same arrangement of the atoms between the same molecules.
2. Run MIN and NVT300 on those file to create restart file for the bond-boost-NVT run. check the propriety of the species file and draw the unit cell with Matlab.
3. find the right O-C pairs for the reaction from the visualization of the unit cell.
4. Adjust the code to the new atom's order.
5. Use OMP and GPU libraries to decrease the run-time.

## #22 - 5.5.19
Planed how to make the code support multi threading by OpenMP and GPU. Figure out how to make the code support unit cell with and without PBC.

#### TODO:
1. Install open-mp package
2. Figure out how to compile the USER-OMP lammps package and run the pair_reaxc_omp.cpp code.
3. Re-write the fix_check_fourset code to support OMP run
4. Re-write the potential code to support multi threading by OpenMP library and omp lammps package.

## #23 - 7.5.19 - meeting with Tamar Raz,Ronnie,Naomi Rom and Yehuda Hassin
Went over the results, found bug with the distance calculation (because of the PBC)
 Talk over the next step- make the code support multi-threading to improve run times and be able to run the extra potential code on large unit cells with thousands of atoms (range of 64:128 , 32:64 molecules)

#### TODO:
1. calculate the cross linking rate, try to achieve 80%
2. Make the code support unit cell with and without PBC correctly to avoid bugs.

## #24 - 19.5.19
figure out how to debug the multi-threading code to make sure it is correct by compare runs with different number of threads (compare the calculated distance between each atoms pair in each run). Also figure out how to measure distance between 2 foursets that far from each other to apply the extra potential on both of them at the same time.

#### TODO:
1. Debug the extra potential code with multi-threading by compare the distances between each atom pair in each run with different number of threads.
2. fix the level2 run with PBC to make sure we getting at the end of the run successful cross-linking process.

## #25 - 26.5.19
Found bug with the distance calculation for the extra potential equals- what makes the level2 run with PBC no to succeed. Found bug in the distances graphs of level2 no PBC. run 10,000 time steps of 128:64 run (level3) and get a successful reaction.
#### TODO:
1. run 1m timesteps of 128:64 run (level3) and send the results to Naomi for review
2. fix the bugs in the python code and the distances file to create correct Graphs.
3. achieve correct cross-linking process in the level2 with PBC file
4. achieve correct cross-linking process in the level3 2:4 file.

## #26 - 30.5.19 - Mail from Naomi
The new distance graphs for level2 runs are now correct.
100K timesteps run of level3 64:128 file looks correct and in the right direction for successful cross-linking process. need to increase the timesteps to make all of the molecules complete the reaction. 
a smaller unit cell need to be run until all of the molecules complete the cross-linking process (shorter run time then the 64:128 file)
#### TODO:
1. run 1M timesteps of 128:64 run (level3) and send the results to Naomi for review.
2. create python script that using the species.out file to create graphs of number of a species as a function of time for each species so we won't have to manually read the whole long species file to decide if a correct cross linking process happened or not.
3. calculate the % cross linking

## #27 - 2.6.19 
working on the DEBUGGING proccess- how to check if the parallel code is working correctly with no problems or bugs, compare to the serial code. add code that read the pattern of the molecules from the extra potential parameters file to check for legal "O-C" pairs (C atom that bonded only to one O atom) and the dists.reax file will follow the distances only between N,O,C and the rest of the atoms.

#### TODO:
1. figure out why the 1M timesteps of 128:64 run crushes with SEG FAULT.
2. complete small runs (make all the molecules achieve the correct cross-linking process), summarize the result's graphs and send them to Naomi.
3. calculate the % cross linking
4. MOST IMPORTANT- compare the output distanced graphs of the same run between different run style- serial, OMP with 1/2/4/8/12 threads, to check if they look the same with very small error (less then 1%).

## #28 - Mailing about serial run VS omp run.
can be read [here](https://github.com/ofekba/project/blob/master/attaches/serial_vs_OMP_dists.pdf)

## #29 - 16.6.19 -Meeting with Tamar Raz, Ronni,Naomi Rom and Yehuda Hassin
Introduce the project and his principles to the new two software engineering students.
Went over all the results we received this year and the cross-linking percent calculation.
decide which Graphs are relevant to the overview for each run and which Graphs need to be added.
went over good runs that at the end break.

#### TODO:
1. try to add 1000 timesteps between each potential operation to cool down the system and avoid system blows
2. edit the species graph to show all of them together and only the 4 first molecules. 
3. get access to the Hebrew University processors for smaller run time (they have 1000 processors)
4. find the parameters for small and large run that achieve higher cross linking percent (86%) 


