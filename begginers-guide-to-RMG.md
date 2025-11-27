<img width="367" height="655" alt="image" src="https://github.com/user-attachments/assets/7ccb9d92-6596-4b8d-818e-2d746ae391f2" />

welcome to the step by step manual designed to guide those of us working on SAF projects!
feel free to edit this page for the sake of clarity.

1) understanding the work process:

<img width="673" height="492" alt="image" src="https://github.com/user-attachments/assets/ec98f699-825a-49f0-b7d6-c8bd7d55c5d6" />

the aim in contributing to RMG is to help it become a more reliable tool for kinetic and thermodynamic modeling. in the image above you can see exactly how this is done. an initial run on RMG will grant us results. through the site - Cantera we can see how accurate said results are. for the sake of perfecting the model, we must suply RMG with more reliable libraries. these libraries will be created through ARC. keep in mind - we could potentialy create many libraries per RMG run, but there is a clever approach to this step. if we simply do a sensitivity analysis, we can discover what reactions and components are affecting the results the most, and then prioritize them when creating new libraries.
<img width="462" height="262" alt="image" src="https://github.com/user-attachments/assets/dc9759ec-63e7-4d90-b323-b3713811f688" />

<img width="813" height="221" alt="image" src="https://github.com/user-attachments/assets/aab44715-dbac-46af-ba53-1c6b3f4acbc5" />


2) runs on RMG - how to:

we will begin by entering "files" and searching for the relevant zeus folder:
<img width="1008" height="475" alt="image" src="https://github.com/user-attachments/assets/db10f239-0307-4832-960c-d5c4e0a776ef" />

now enter "runs" and then the file labled "RMG"

the folders presented next are regarding the different molecules being researched. Choose 
the molecule you’re interested to run on. 

<img width="781" height="262" alt="image" src="https://github.com/user-attachments/assets/e7ceda88-4942-4c92-b08c-9d2c36024558" />

Next, a display of all the different runs will appear. 

<img width="963" height="470" alt="image" src="https://github.com/user-attachments/assets/690a07c7-3d66-41f9-acb0-38a0564f911a" />

for the sake of the new run we will open a blank folder and name it indicitivley. The new folder must contain an input file and a submit file. those are the only two required, and it's best to leave the folder with only them. "Input" contains all the information required for RMG to understand how to operate. "submit" is crucial in order to close the command. The submit file must 
introduce the file by name, so it's best to take the usual submit format and only change the file name within it.

<img width="1077" height="457" alt="image" src="https://github.com/user-attachments/assets/604814af-6906-49b9-bec3-b15b289f29f7" />

submit file display: 
<img width="1112" height="518" alt="image" src="https://github.com/user-attachments/assets/6ff31e5b-b417-4333-b7c9-c992bb4d871e" />

it’s crucial to make sure the file mentioned in the submit command is the relevant one.  
(at the #PBS and at line 10 where it says “PBS_O_WORKDIR”).


the input file:

the input file is more complex than the submit file. It contains all the reaction participants, temperature and pressure boandaries, core and edge definitions, and plenty more. some of the the bits specified in the input file are mandatory, while others are completley optional. begginers are advised to read through RMGs website which contains a whole manual describing how to put an input file together.

https://reactionmechanismgenerator.github.io/RMG-Py/users/rmg/input.html




