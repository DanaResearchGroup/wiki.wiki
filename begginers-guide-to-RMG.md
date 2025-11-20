<img width="367" height="655" alt="image" src="https://github.com/user-attachments/assets/7ccb9d92-6596-4b8d-818e-2d746ae391f2" />

welcome to the step by step manual designed to guide those of us working on SAF projects!
feel free to edit this page for the sake of clarity.

1) understanding the work process:

<img width="673" height="492" alt="image" src="https://github.com/user-attachments/assets/ec98f699-825a-49f0-b7d6-c8bd7d55c5d6" />

the aim in contributing to RMG is to help it become a more reliable tool for kinetic and thermodynamic modeling. in the image above you can see exactly how this is done. an initial run on RMG will grant us results. through the site - Cantera we can see how accurate said results are. for the sake of perfecting the model, we must suply RMG with more reliable libraries. these libraries will be created through ARC. keep in mind - we could potentialy create many libraries per RMG run, but there is a clever approach to this step. if we simply do a sensitivity analysis, we can discover what reactions and components are affecting the results the most, and then prioritize them when creating new libraries.



