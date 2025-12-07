<img width="885" height="453" alt="image" src="https://github.com/user-attachments/assets/59f18883-4b59-4293-a377-ca7492d5e53a" />

welcome to the step by step manual designed to guide those of us working on SAF projects!
feel free to edit this page for the sake of clarity.



**1) understanding the work process:**

<img width="673" height="492" alt="image" src="https://github.com/user-attachments/assets/ec98f699-825a-49f0-b7d6-c8bd7d55c5d6" />

the aim in contributing to RMG is to help it become a more reliable tool for kinetic and thermodynamic modeling. in the image above you can see exactly how this is done. an initial run on RMG will grant us results. through the site - Cantera we can see how accurate said results are. for the sake of perfecting the model, we must suply RMG with more reliable libraries. these libraries will be created through ARC. keep in mind - we could potentialy create many libraries per RMG run, but there is a clever approach to this step. if we simply do a sensitivity analysis, we can discover what reactions and components are affecting the results the most, and then prioritize them when creating new libraries.

<img width="462" height="262" alt="image" src="https://github.com/user-attachments/assets/dc9759ec-63e7-4d90-b323-b3713811f688" />

<img width="813" height="221" alt="image" src="https://github.com/user-attachments/assets/aab44715-dbac-46af-ba53-1c6b3f4acbc5" />




**2) runs on RMG - how to:**

we will begin by entering "files" and searching for the relevant zeus folder:

<img width="563" height="551" alt="image" src="https://github.com/user-attachments/assets/589c915c-73ee-4a46-94c3-23a2921ba7d2" />

now enter "runs" 

<img width="1367" height="246" alt="image" src="https://github.com/user-attachments/assets/030abcb4-4bcc-4c9a-9ff2-ae405f6f2ace" />

and then the file labled "RMG"

<img width="978" height="427" alt="image" src="https://github.com/user-attachments/assets/bd57c78e-39e5-4afa-b50b-bc64f5542e56" />

the folders presented next are regarding the different molecules being researched. Choose 
the molecule you’re interested to run on. 

<img width="635" height="270" alt="image" src="https://github.com/user-attachments/assets/df84b655-a251-4920-8a62-8127010630a0" />

Next, a display of all the different runs will appear. 

<img width="842" height="432" alt="image" src="https://github.com/user-attachments/assets/8ba927d7-3b29-46ce-b18b-d016b53c8991" />

for the sake of the new run we will open a blank folder and name it indicitivley. The new folder must contain an input file and a submit file. those are the only two required, and it's best to leave the folder with only them. "Input" contains all the information required for RMG to understand how to operate. "submit" is crucial in order to close the command. The submit file must 
introduce the file by name, so it's best to take the usual submit format and only change the file name within it.

<img width="401" height="143" alt="image" src="https://github.com/user-attachments/assets/6ba03874-b564-4a1b-8b63-d525bd123e5c" />

submit file display: 
<img width="1112" height="518" alt="image" src="https://github.com/user-attachments/assets/6ff31e5b-b417-4333-b7c9-c992bb4d871e" />

submit file contents:
--------------------------------------------------------------------

#!/bin/bash -l

#PBS -N iso3005_RMG
#PBS -q alon_q
#PBS -l walltime=500:00:00
#PBS -l select=1:ncpus=16
#PBS -o out.txt
#PBS -e err.txt

PBS_O_WORKDIR=/home/peleg.avnaim/Runs/RMG/isooctane/iso3005
cd $PBS_O_WORKDIR

conda activate rmg_env

touch initial_time

python-jl /home/peleg.avnaim/Code/RMG-Py/rmg.py -n 16 input.py

touch final_time

-----------------------------------------------------------------------------------

it’s crucial to make sure the file mentioned in the submit command is the relevant one.  
(at the #PBS and at line 10 where it says “PBS_O_WORKDIR”).


the input file:

the input file is more complex than the submit file. It contains all the reaction participants, temperature and pressure boandaries, core and edge definitions, and plenty more. some of the the bits specified in the input file are mandatory, while others are completley optional. begginers are advised to read through RMGs website which contains a whole manual describing how to put an input file together.

https://reactionmechanismgenerator.github.io/RMG-Py/users/rmg/input.html

for a run to take place – right click on the file display and choose “open remote/local”, then enter your password and click enter to ensure the process begins.
It’s usually best for the run to happen remotely since the run tends to be quite heavy.

<img width="970" height="357" alt="image" src="https://github.com/user-attachments/assets/232bf7b2-a4f9-4955-a4d0-a1445a792733" />

the command “sb” will run the file, and the comment “st” will check its status. 
In case there is a requirement to terminate the run, the relevant command is – “qdel “ + “file 
number”. 
The refresh command is ctrl R. 
As the file runs, RMG works through all the possible different reactions with regards to 
likelihood. The results will be a display of the most probable outcomes. 

A word regarding “smiles”: 

Smiles is a method used to translate molecule builds to a form more comfortable for the 
computer to understand. It's kind of like the computers substitute for IUPAC. every material’s Wikipedia page should contain it's smiles.

<img width="781" height="417" alt="image" src="https://github.com/user-attachments/assets/9f7be37e-96a1-44f4-a19b-7a6b9a335ad2" />

Given the smiles, the RMG webpage can use it to draw the molecule under “molecule 
search” 
<img width="757" height="502" alt="image" src="https://github.com/user-attachments/assets/887860b2-c448-4b8d-bbe2-0712cbe6e4df" />

**3) Cantera:**

Cantera is the program we use to visualize the results from RMG run and compare them to the 
real results.
in order to display your run results, search for the file named "cantera" which is meant to appear in the folder once the run is complete. 

<img width="872" height="430" alt="image" src="https://github.com/user-attachments/assets/b07dcb02-71fa-4c55-afaf-223f9653ea5a" />

inside it you will find the appropriate YML files which contain the display instructions for Cantera.

<img width="812" height="305" alt="image" src="https://github.com/user-attachments/assets/5686b0fc-651a-4b56-ab16-3a8a38e57100" />

copy the files, and head to home and find the file named cantera. inside it you will find relevant material folders:
 
<img width="1046" height="561" alt="image" src="https://github.com/user-attachments/assets/6fdb112a-fd1d-4763-ba20-ae28b161b30d" />

within each material folder, the files are sectioned per run. open a new one with the corresponding name and paste your new YML files.
there is one more file we need in order to display our results, and that is the python file itself

<img width="1107" height="367" alt="image" src="https://github.com/user-attachments/assets/81d25573-0109-40ad-89f0-589f377630a5" />

it is easy to find in neighboring folders and can also be coppied and pasted in to your new file. just be sure to change the directory from within so that the correct YML file is displayed.

<img width="1116" height="618" alt="image" src="https://github.com/user-attachments/assets/7cf5f904-30f3-44f8-aeb3-2cc37f811615" />

now that we have a new folder with the two crucial files, we can display on Cantera. to see the results, simply  right click and choose open terminal → 
The commands from here are : “ct” and then “j”. 
A successful command will look like this: 

<img width="1085" height="522" alt="image" src="https://github.com/user-attachments/assets/623af748-6f62-402b-9031-7336a5333d23" />

Jupyter will open and display the file created with the appropriate name: 

<img width="1090" height="563" alt="image" src="https://github.com/user-attachments/assets/96c81dcd-19c1-494e-8977-3cd6b3204329" />

double click on the ipynb file and a display like this will appear:

<img width="1026" height="626" alt="image" src="https://github.com/user-attachments/assets/0c582c9d-486e-40c7-b2ca-365146cba61c" />

This graph represents the similarity between the results of the run and the real results. This is 
the representation of the success of our run. This graph determines whether or not a 
sensitivity check is required, and a new library should be created for the sake of tuning our 
accuracy.




**4) Sensitivity check:**

in order to understand what materials and reactions have the biggest impact we need to take a look at another folder created by the RMG run called "solver" this is another example of a folder best saved on another area in the computer for the sake of orginization.

<img width="1001" height="573" alt="image" src="https://github.com/user-attachments/assets/0edcb739-4312-4268-8d3c-0c186f06886c" />

Enter home and then enter "SA_solver_jobs"

<img width="942" height="423" alt="image" src="https://github.com/user-attachments/assets/ab1be85b-da40-4a33-b34b-f893ae0dbba6" />

choose isooctane/nheptane and then open new folder with matching name to the run and paste in the solver results.
Inside the file there should be a graphing that looks like this: 

<img width="792" height="567" alt="image" src="https://github.com/user-attachments/assets/a5df9ef0-5e5d-4b43-a186-fdf54f1667ce" />

This is the display of the participating components sorted by the size of their impact in the 
reaction. The larger the bar, the bigger the impact.  

here is a useful video which explains the meaning of the graphs in depth - https://www.youtube.com/watch?v=EuCk2HmIe1o

withing the same RMG file where the run was complete, you will find a file named "output.html"

<img width="1208" height="611" alt="image" src="https://github.com/user-attachments/assets/0e6ef937-a4a9-4646-8dfe-949abd058ab6" />

double click this file to find an entire display of the materials which participated in the run:

<img width="1208" height="762" alt="image" src="https://github.com/user-attachments/assets/32d7bb64-47ac-4a1c-a146-e056cde19467" />

and if you scrole down - you will find all the reactions of the run, displayed numericaly:

<img width="852" height="532" alt="image" src="https://github.com/user-attachments/assets/1fab1d2c-14b6-4c3a-af2c-6c23512713db" />

the right most coloumn contains the library used to calculate that specific reaction. now the real work begins -
we must find the most impactful reactions, and search for them in the HTML file. then we must check the library used to calculate them. when we find reactions calculated be "weak" libraries, or by an RMG estimation (H_abstraction or R_recombination) those are the reactions we shall target when creating new and more accurate libraries.
in case of doubt about certain library accuracy, you can always go to the RMG website and enter the "kinetic search" section.

<img width="645" height="575" alt="image" src="https://github.com/user-attachments/assets/7decb982-6e0a-420d-8c7e-1d473c7fcd30" />

simply type in the smiles of every reactant and product and press search.
you will recieve data on how RMG calculates that specific reaction and you can judge whether or not it is accurate enough.

<img width="1422" height="106" alt="image" src="https://github.com/user-attachments/assets/4b8ab8bd-4b32-4c4e-aaf2-69fc6f803262" />
<img width="1032" height="910" alt="image" src="https://github.com/user-attachments/assets/5325d991-3844-4146-9d5f-237a1ecd5ea2" />

if you are unsure of the smiles of a certain molecule, you can always simply click on it in the HTML file, and the RMG website will open right up with all the details.
for example - if we want to discover the smiles of :
<img width="1080" height="96" alt="image" src="https://github.com/user-attachments/assets/4e9d356b-89af-4ffe-b4ae-08af6e8cee49" />

one click will give us:

<img width="742" height="732" alt="image" src="https://github.com/user-attachments/assets/1473c749-2c51-41d2-8bf8-57db289e43a3" />




**5) creating a new library using ARC:**

After analyzing the "problematic" reactions and materials in the RMG run, we can create brand new libraries that will help calculate the next run more accurately.
in the RUNS folder we will enter ARC, and then find the material we are researching and create a new file for our run.
similarly to the methods used for running an RMG calculation, ARC requires an input and submit file, only this time the input file is less complex.

here's an example for an input file's contents:

<img width="845" height="635" alt="image" src="https://github.com/user-attachments/assets/741cacf7-5936-49d6-94bd-27fed9cddc67" />

and in text:
-----------------------------------------------------------------------------
project: iso1000

level_of_theory: CCSD(T)-F12/aug-cc-pvtz//wb97xd/def2tzvp

compute_thermo: true

allow_nonisomorphic_2d: True

job_types:

  rotors: false

  conf_opt: true

  fine: true

  freq: true

  opt: true

  sp: true

species:

  - label: "o2"

    smiles: "[O][O]"

  - label: "[CH2]C(C)CC(C)(C)C"

    smiles: "[CH2]C(C)CC(C)(C)C"

  - label: "CC(CO[O])CC(C)(C)C"

    smiles: "CC(CO[O])CC(C)(C)C"

reactions:
  - label: "o2 + [CH2]C(C)CC(C)(C)C <=> CC(CO[O])CC(C)(C)C"
-----------------------------------------------------------------------------


the submit file should look like this:

<img width="671" height="391" alt="image" src="https://github.com/user-attachments/assets/2e3bfd1a-1ec9-4c5e-8aa1-664708fbe1d9" />

and in text:
-----------------------------------------------------------------------------

#!/bin/bash

#PBS -N iso2810

#PBS -q alon_q

#PBS -l select=1:ncpus=10:host=n170

#PBS -o out.txt

#PBS -e err.txt

source /home/peleg.avnaim/.bashrc

cd $PBS_O_WORKDIR

conda activate arc_env

python /home/peleg.avnaim/Code/ARC/ARC.py input.yml

-----------------------------------------------------------------------------


(be sure to change the file name to the one you're operating on.


the command for running these files is "sb" and a status check is "st".
*this step also requires a password

a successful run will provide us with a brand new library which can be located in a new file named "output":

<img width="702" height="373" alt="image" src="https://github.com/user-attachments/assets/62f66c9f-db66-4e3f-997f-98d8b0974599" />

which should contain another file named "RMG libraries":

<img width="742" height="200" alt="image" src="https://github.com/user-attachments/assets/9d0359b0-6bdc-4442-85cd-e61990482c0c" />

the library itself will present as a new python file.

<img width="741" height="187" alt="image" src="https://github.com/user-attachments/assets/9e921eaa-b225-4bcc-b080-f4ae0c809771" />


example of library content:

<img width="655" height="540" alt="image" src="https://github.com/user-attachments/assets/e5b81c0e-379c-4e60-a7d9-a4e69d36070a" />

it's recommended to copy it to 

/home/peleg_liza/Code/RMG-database/input/thermo/libraries


**be sure to add the new library to the input file on your next run, and watch the display of the graph on Cantera improve :)**

**best of luck!**


<img width="898" height="457" alt="image" src="https://github.com/user-attachments/assets/13fb55d8-b5c2-49af-a84c-9ad5790cc40e" />

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~