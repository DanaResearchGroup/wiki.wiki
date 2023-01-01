# Importer<br>
Importer is an interactive tool which helps to extract the species in a Chemkin file (.inp). <br>
<br>
RMG-Py:<br><br>
Open a new terminal:<br>
`rmge`<br>
`rmgcode`<br>
`git remote add alondg https://github.com/alongd/RMG-Py.git` <br>
Open a new branch on your local: `git checkout -b rmgpy_importer alongd/importer`<br>
`git fetch`<br>
Compile the code (many changes): <br>`make clean` <br> `make`<br>

Now let's create an old version of rmg environment: `deact`<br>

Make sure Mamba is installed: `conda install mamba -n base -c conda-forge`<br>
Then create the environment: `mamba env create -f environment.yml`<br>
Make sure that Cherrypy is installed: `conda install cherrypy `<br>
Go to: `/home/[user_name]/anaconda3/envs/rmg_importer/lib/` , copy the file: `libmkl_rt.so.1` and paste in the same folder and rename it to: `libmkl_rt.so.2`<br>

RMG-Database:<br>
Open a new terminal.<br>
 `rmge` <br> `dbcode` <br> 
`git fetch`<br>
`git remote add alongd_db https://github.com/alongd/RMG-database.git`<br> <br>


Create a new folder and paste your Chemkin file (.inp) [make sure you have the thermo data inside or in another file and edit the imoort.sh in which file everything is located]. Create inside that folder, a new file `importer.sh` and copy the following content in  (make sure to change the name of your Chemkin file and that the file is executable):<br>
```
#!/bin/bash
#BSUB -J port8084
#BSUB -oo output.log
#BSUB -eo error.log
#BSUB -n 1

# Run under a profiler
# Serve on Port 8084
python -m cProfile -o importChemkin.profile $rmgpy_path/importChemkin.py \
	--species Chemkin_file_name.inp \
	--reactions Chemkin_file_name.inp \
	--thermo Chemkin_file_name.inp \
	--known SMILES.txt \
	--port 8084 --noqm
gprof2dot -f pstats  importChemkin.profile | dot -Tpdf -o importChemkin.profile.pdf 
```
<br>

In the same folder, create a txt file `SMILES.txt` of small species that also exist in the Chemkin file. It's a good start point for the Importer tool. For instance: <br>
```
AR            [Ar]
HE            [He]
N2            N#N
DMF           Cc1ccc(o1)C
furan         c1ccoc1
naphthalene   c1c2ccccc2ccc1
C6H6          c1ccccc1
toluene       Cc1ccccc1

H2            [H][H]
H2O           O
H2O2          OO
CH4           C
HCHO          C=O
CH3OH         CO
CO2           O=C=O
C2H6          CC
C2H5OH        CCO
C2H5OOH       CCOO
CH3COOOH      CC(=O)OO
C3H8          CCC
```

<br>
Open a terminal in that folder, activate the new environment:<br> 

`conda activate rmg_importer` 
then write: 
`./importer.sh`
<br><br>

While running the Importer tool, you can interactively view the output: [http://localhost:8084](http://localhost:8084)
<br>
