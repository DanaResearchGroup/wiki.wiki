We have a license for Gaussian16 on Zeus.
1) Copy the g16 folder (`/usr/local/g16`) from Zeus to a local folder 
2) Open `.bashrc` file and add the following line after changing its path: `export PATH="$PATH:[put-here-the-path-to-your-local-g16-folder]"`
3) Open terminal and type: `source ~/.bashrc`
4) go to your local `g16` folder and open `setup.sh` file
5) On line 11, change the path to your local g16 folder: `export g16root=[put-here-the-path-to-your-local-g16-folder]`
6) Assuming that you already have Gaussview installed: go to line 21 and change the path to your local folder of Gaussview: `export GV_DIR="[put-here-the-path-to-your-local-gv-folder]"`
7) Open terminal and type: `bash ./setup.sh`
8) Open Gaussview, create a job under `calculate` tab. If the submit button appears, g16 and gv are connected.
![g16](https://github.com/user-attachments/assets/41e67131-8106-4b6f-8d4b-d8c17d8cdcf9)
