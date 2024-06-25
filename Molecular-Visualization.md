# GaussView

Gaussian has two additional standalone tools that can be used for further molecular analysis of a Gaussian optimization output: **[Formchk](https://gaussian.com/formchk/)** and **[Cubegen](https://gaussian.com/cubegen/)**. These are included in Gaussian installation and should therefore be ran on the servers.

**Formchk** converts the checkpoint file generated during a Gaussian job to a text version of the file, which can then be loaded into GaussView.
Since ARC deletes the checkpoint file once a Gaussian job is completed, the following line should be added to the submit.py file in your .arc folder, below the Gaussian execution line:

`cp check.chk check.txt`

Be sure to delete this line from the submit.py file once finished, since the check files are very large and should be deleted upon completion.<br>
Once the job is finished, the check file extension should be changed back to .chk. To generate the formcheck file, run the following command in terminal:

`<path_to_gaussian>/formchk <chk_file_name>.chk <fchk_file_name>.fchk`

For example, on Zeus: `/usr/local/g09/formchk check.chk formchk.fchk` 


**Cubegen** generates cube files from the formcheck file, and can be used for several applications.
Similar to formcheck, Cubegen is run through the following command line (for more details check Gaussian website):

`<path_to_gaussian>/cubegen 0 kind <fchk_file_name>.fchk <cube_file_name>.cub npts h`

`kind` determines the type of analysis to be made, and `npts` determines the grid resolution (0 is the default).

### Examples:
1. **Molecular orbitals** can be visualized by running (for example): `/usr/local/g09/cubegen 0 MO=All fchkfile.fchk MO_All.cub 0 h`. <br>
Stating `MO=All` request to calculate all molecular orbitals.<br>
Open the formcheck file in GaussView, go to _Results_ -> _Surfaces/Contours_. Under _Cube Actions_, choose _Load Cube_, and select the generated Cube file. To view a specific orbital, mark it and under _Surface Actions_ and choose _New Surface_. <br>
Additional information can be found [here](https://www.somewhereville.com/2014/06/07/generating-molecular-orbitals-and-visualizing-assorted-properties-with-the-gaussian09-cubegen-utility/).

2. **Electron density** - this is  a two step calculation. Calculate the total SCF density by running: `/usr/local/g09/cubegen 0 density=scf formchk.fchk tot_den_SCF.cub 0 h`, and the electrostatic potential (ESP) by running: `/usr/local/g09/cubegen 0 potential=scf formchk.fchk ESP.cub 0 h`.
To visualize the electron density, open the total density cube file in GaussView. Go to _Results_ ->  _Surfaces/Contours_. Under _Cube Actions_, you will see the loaded cube. Make sure it's marked, and under _Surface Actions_ choose _New Surface_. This will show the total density calculated. Hide it by clicking again on _Surface Actions_ and choosing _Hide Surface_. In the next step, load the ESP Cube file, and under _Surface Actions_ choose _New Mapped Surface_. Make sure the correct Cube is chosen, i.e., ESP.<br>
To see the molecule and the surface together, go to _View_ -> _Display Format_ -> _Surface_, and change the format to transparent. <br>
Additional information can be found [here](https://www.youtube.com/watch?v=DnmOk-COssQ) and [here](https://www.cup.uni-muenchen.de/ch/compchem/pop/mep1.html).

# PyMOL

See https://pymol.org/

# ChemCraft

See https://chemcraftprog.com/

# QuteMol

See https://qutemol.sourceforge.net/