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
2. Try to change the position of the atoms on the restart file to create the triger event to add the potential
3. Continue writing the code and find lammps function that add the wanted potential with the force parameters from the article OR write a function that do it.

## #7 - 23.12.18
start planning the potential code, using pair_style template. base on pair_lj_cut.cpp, pair_lj_cut.h.

#### TODO:
1. fixing the code of fix_reaxc_ofek.cpp, figure out what "guest atoms" is and their effect on the number of iterations.
2. writing pait_style code for the potential we use.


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
1. add the potential to the right pait_reax.cpp code with flag that counts num of timesteps until 10,000 and reset every time we re-add the potential.
2. add the potential code to lammps and compile
3. run from the fix code the potential code

## #10 - 13.1.19
check the forces calculated, run the simulation dump files on OVITO to check the results

#### TODO:
1. check the distance
2. follow the distances between N-C, O-H, O-C pairs
3. fix the code to improve the results

## #11 - 20.1.19 - meeting with Tamar Raz and Yehuda Hassin
Run the simulation dump files on OVITO to check the if the reaction happens, check the units corrections. Went over the article and change the F1 force parameters to fix the results. Reduce the number of timesteps that we run the potential to 2000 to avois the escape of H atoms.

#### TODO:
1. Run the dump files in Ovito with the bonds connections 
2. follow the distances between N-C, O-H, O-C pairs and the bonds of each atom at the initialize state. write a python code that follows those distances and print a Graph for each pair of atoms in time.
3. figure out which H atom is escape the box of the simulation and why.
4. calculate the added energy, check if the law of Conservation of Energy exist in the system.



