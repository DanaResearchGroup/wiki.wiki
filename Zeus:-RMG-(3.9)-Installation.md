# !!!! Please Note THIS IS NEEDS TESTING !!!!

If you attempt to install RMG 3.9 please speak to Calvin so it can be checked together

# RMG Installation: Zeus

## Logging into Zeus

*Required: Zeus Account*

In order to log into Zeus, you will need to be on the Technion network and a terminal/PowerShell (command-line shells)

Using your command-line shell, enter your login details:

```bash
ssh <zeus-username>@zeus.technion.ac.il
```

You will then be prompted to enter your password. This password is the same as your Technion password for all other services (email, moodle etc.). Notice that when you are entering your password into the terminal, you will **NOT SEE ANY INDICATION** that you password is being entered. That is normal. Just type your password and then press `enter`

## Installing mambaforge or miniforge

As of September 2023, mambaforge is [discouraged](https://github.com/conda-forge/miniforge#miniforge3) by the community as miniforge is identical to mambaforge. However, it has not been deprecated due to its wide usage. Saying that, reports of mamabforge bugs will not be resolved.

Assuming you are logged into Zeus through your chosen command-line shell, enter the following to install miniforge:

```bash
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh
```

## Downloading RMG-Py and RMG-Database

Two Installation Options:

1. [Option 1: Using HTTPS](#https-download) - *Easy to do, however, problematic for creating your own branches etc.*
2. [Option 2: Using SSH](#ssh-download) - *Recommended, but requires extra steps*

The RMG-Py repository can be found [here](https://github.com/ReactionMechanismGenerator/RMG-Py)
The RMG-Database repository can be found [here](https://github.com/ReactionMechanismGenerator/RMG-database)

### HTTPS Download

HTTPS is a less secure way to communicate with GitHub and as of August 2021, you cannot authenticate with your password via HTTPS.

However, this is still a perfectly valid option to download repositories in the short term.

Assuming you have logged into Zeus via a command-line shell, you then can do the following (if preferred)

```bash
mkdir -p Code
cd ~/Code
```

Now, to download RMG-Py and RMG-Database using HTTPS

```bash
git clone https://github.com/ReactionMechanismGenerator/RMG-Py.git
git clone https://github.com/ReactionMechanismGenerator/RMG-database.git
```

### SSH Download

SSH is a more secure protocol in the sense that the authentication key is difficult to leak or crack.

You will first need to set up an SSH Key with GitHub, instructions can be found here to generate a key:

[Generating SSH Key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux#generating-a-new-ssh-key) - *Note: You do not need to enter a password at step 3 in the isntructions. You can keep it empyt and just press `enter`*

Once you have generated a key, you will need to add the SSH Key to your github account. Instructions can be found here:

[Adding SSH Key to GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account#adding-a-new-ssh-key-to-your-account)


Assuming you have logged into Zeus via a command-line shell, you then can do the following (if preferred)

```bash
mkdir -p Code
cd ~/Code
```

Finally, once those steps are complete, you can now download RMG-Py and RMG-Database using SSH

```bash
git clone https://github.com/ReactionMechanismGenerator/RMG-Py.git RMG-Py
git clone git@github.com:ReactionMechanismGenerator/RMG-database.git
```

> Note - If you want to keep your RMG-Py 3.7 version, then change RMG-Py to RMG-PY_3.9
> For example: `git clone https://github.com/ReactionMechanismGenerator/RMG-Py.git RMG-Py_3.9`

## Install RMG-Py Environment

After `git cloning` RMG-Py and RMG-Database, you will need to change to the RMG-Py directory:

```bash
cd RMG-Py
```

Now, you will be installing the Python environment for RMG-Py, and it is named `rmg_env`. 

:exclamation: **ENSURE YOU HAVE MINIFORGE/MAMBAFORGE BEFORE PROCEEDING!** :exclamation:

In your command-line shell, enter the following:

```bash
sed -i 's/^  - rmg::symmetry$/  - connie::symmetry/' environment.yml
mamba env create -f environment.yml
```
The reason we are doing `sed` command is because Zeus does not have the necessary packages for the most up-to-date `symmetry` so we need to acquire the older version that is still supported on Zeus

> Note: Again if you are intending to keep your old RMG-Py (3.7) and install the new one, then `mamba env create -f environment.yml` $\rightarrow$ `mamba env create -f environment.yml -n rmg_39_env`
> If you follow this route, then make sure you do `rmg_39_env` for everything rather than `rmg_env`


Once the environment, `rmg_env` has been installed (this can take some time, so please be patient), you will need to activate the environment

```bash
conda activate rmg_env
```

Then we need to ensure we have two packages installed on Zeus. One for home environment and one for rmg_env (which will reduce time later)

```bash
wget -qO- https://install.julialang.org | sh -s -- --yes --default-channel 1.10
mamba install -y conda-forge::pyjuliacall
```

> Note:
If these commands return an error due to being unable to find the conda/mamba command, try to either close and reopen your terminal to refresh your environment variables or type the following command.
>
>```bash
>source ~/.bashrc
>```

## Compiling RMG-Py

After the activation of the RMG environment, `conda activate rmg_env`, you will need to compile RMG. You will need to be in the RMG-Py folder to run the next command:

```bash
make -j$(nproc)
```

Again, this is a time consuming process so please be patient.

## Modifying Environment Variables

You will need to add RMG-Py to the PYTHONPATH to ensure that you can access RMG modules from any folder. This is important before the next step in which julia dependencies are installed. Also, add your RMG-Py folder to PATH to launch `rmg.py`` from any folder.

```bash
nano ~/.bashrc
```

Copy and paste these three lines into the `.bashrc` file. 

:exclamation::exclamation:**PLEASE EDIT THE PATH TO REFLECT THE CORRECT PATH TO RMG-Py**:exclamation::exclamation:

```bashrc
export PYTHONPATH=~/Code/RMG-Py/:$PYTHONPATH
export PATH=~/Code/RMG-Py/:$PATH
alias rmgdir=~/Code/RMG-Py
```

> **NOTE**: I have provided the assumed path of RMG-Py above assuming you followed the steps. The `alias` is a way of being able to always change directory to the RMG-Py folder when you type into the terminal `rmgdir`

## Installing ZLIB

Now, this is the part of the instructions that makes installtion of RMG unique in Zeus compared to a local installation.

The current OS on Zeus is CentOS 7.9 - It does not include a library file version `zlib 1.2.9` - We need to rectify this.

In your command-line shell, while logged into Zeus, do the following - please changed `<USERNAME>` to the username you use for Zeus:

```bash
cd
wget https://github.com/madler/zlib/archive/refs/tags/v1.2.9.tar.gz
tar -zxvf v1.2.9.tar.gz
cd zlib-1.2.9
./configure --prefix=/home/<USERNAME>/bin/
make -j$(nproc)
make install
export LD_LIBRARY_PATH=/home/<USERNAME>/bin/lib:$LD_LIBRARY_PATH
export LD_PRELOAD=/home/<USERNAME>/bin/lib/libz.so.1.2.9:$LD_PRELOAD
```

## Install Julia and Link to Python

* Please make sure you completed the ZLIB step.
* Ensure that `rmg_env` is activated.

This is the most precarious part of the RMG installation.

In your command-line shell, do the following (You MUST be in the `RMG-Py` folder)

```bash
cp -a install_rms.sh install_rms.sh.bak
line=$(grep -nF 'RMS install error - continuing anyway' install_rms.sh | head -n1 | cut -d: -f1)
echo $line

sed -i "${line}i\\
\\
# Ensure Julia uses conda's libstdc++\\
JDIR=\"\$(julia -e 'println(joinpath(Sys.BINDIR,\"..\",\"lib\",\"julia\"))')\"\\
[ -f \"\$JDIR/libstdc++.so.6.bak\" ] || mv \"\$JDIR/libstdc++.so.6\" \"\$JDIR/libstdc++.so.6.bak\" 2>/dev/null || true\\
ln -sf \"\$CONDA_PREFIX/lib/libstdc++.so.6\" \"\$JDIR/libstdc++.so.6\" || cp -L \"\$CONDA_PREFIX/lib/libstdc++.so.6\" \"\$JDIR/libstdc++.so.6\"\\
\\
" install_rms.sh
```

```bash
bash install_rms.sh
```

If all goes accordingly, then you have completed the installation. Congratulations!

## Example Runs

You may want to test your RMG installation.

* Ensure `rmg_env` is activated.
* Ensure your command-line shell is in the RMG-Py directory.

1. Unit test suite: this will run all the unit tests in the rmgpy and arkane packages

    ```bash
    make test
    ```

2. Functional test suite: this will run all the functional tests in the rmgpy and arkane packages

    ```bash
    make test-functional
    ```

3. Database test suite: this will run the database unit tests to ensure that groups, rate rules, and libraries are well-formed:

    ```bash
    make test-database
    ```
