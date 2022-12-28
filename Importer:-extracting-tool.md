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
Make sure that Cherrypy is installed: `conda install cherrypy `<br><br>
RMG-Database:<br>
Open a new terminal.<br>
 `rmge` <br> `dbcode` <br> 
`git fetch`<br>
`git remote add alongd_db https://github.com/alongd/RMG-database.git`<br> 
Compile the code (many changes):<br> `make clean` <br> `make`<br><br>

Create a new folder in which your Chemkin file (.inp) is located. Create inside that folder, a new file `importer.sh` and copy the following content in:<br>
