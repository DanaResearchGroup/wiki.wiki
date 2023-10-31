# Install RMG-Py (Local)

This page will guide you through the process of installing RMG-Py on your computer. RMG-Py is a Python package that allows you to run RMG on your computer. We will be using RMG-Py to run ARC and T3.

> :exclamation:**Note:**:exclamation: This installation instructions is for installing RMG-Py locally. If you would like to install RMG-Py on a remote server, please see [Install RMG-Py (Remote)](InstallRMGPyRemote.md).

> :exclamation:**Note:**:exclamation: These instructions are for Linux. There is no Windows version of RMG-Py. If you would like to install RMG-Py on Mac - Seek out your colleagues, they can point you to someone who can assit.**

## 1. Insalling System-Level Dependencies

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Ensure that your system is up to date by running the following commands:

    ```bash
    sudo apt update
    sudo apt upgrade
    sudo apt install git gcc g++ make
    ```

    These include Git for version control, GNU Make, and the C and C++ compilers from the GNU Compiler Collection (GCC) for compiling RMG.

## 2. Download RMG-Py and RMG-Database

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Go to your home directory:

    ```bash
    cd ~
    ```

3. Create a directory called Code for RMG-Py and RMG-Database:

    ```bash
    mkdir Code
    cd Code
    ```

4. We have two options for downloading RMG-Py and RMG-Database. You can either use HTTPS or SSH. We recommend using SSH because it allows you to push and pull code from GitHub without having to enter your username and password every time.

    [**Option 1: SSH**] Clone the RMG-Py repository using SSH:

    ```bash
    git clone git@github.com:ReactionMechanismGenerator/RMG-Py.git
    git clone git@github.com:ReactionMechanismGenerator/RMG-database.git
    ```

    [**Option 2: HTTPS**] Clone the RMG-Py repository using HTTPS:

    ```bash
    git clone https://github.com/ReactionMechanismGenerator/RMG-Py.git
    git clone https://github.com/ReactionMechanismGenerator/RMG-database.git
    ```

## 3. Install RMG-Py Environment

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Go to the RMG-Py directory:

    ```bash
    cd ~/Code/RMG-Py
    ```

3. Create a new environment called `rmg_env`:

    ```bash
    mamba env create -f environment.yml
    ```

4. Activate the environment:

    ```bash
    conda activate rmg_env
    ```

## 4. Compile RMG-Py

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Go to the RMG-Py directory:

    ```bash
    cd ~/Code/RMG-Py
    ```

3. Activate the environment:

    ```bash
    conda activate rmg_env
    ```

4. Compile RMG-Py:

    ```bash
    make
    ```

    This is a long process. It may take several minutes to complete.

## 5. Modify .bashrc

Add RMG-Py to the PYTHONPATH to ensure that you can access RMG modules from any folder. This is important before the next step in which julia dependencies are installed. Also, add your RMG-Py folder to PATH to launch `rmg.py` from any folder.

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Open the `.bashrc` file in a text editor:

    ```bash
    nano ~/.bashrc
    ```

3. Add the following lines to the end of the file:

    ```bash
    export PYTHONPATH=$PYTHONPATH:~/Code/RMG-Py
    export PATH=$PATH:~/Code/RMG-Py
    ```
4. Save the file by pressing `Ctrl+O` and then `Enter`.
5. Exit the text editor by pressing `Ctrl+X`.
6. Reload the `.bashrc` file:

    ```bash
    source ~/.bashrc
    ```

## 6. Install Julia

Julia is a programming language that is used by RMS which RMG interfaces. We will install Julia and the necessary Julia packages.

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Activate the environment:

    ```bash
    conda activate rmg_env
    ```

3. Copy the following command and paste it into the terminal:

    ```bash
    julia -e 'using Pkg; Pkg.add(PackageSpec(name="PyCall", rev="master"));Pkg.build("PyCall");Pkg.add(PackageSpec(name="ReactionMechanismSimulator",rev="main")); using ReactionMechanismSimulator;'
    ```

    This will install Julia and the necessary Julia packages. Know that it takes a while to install Julia and the Julia packages. It may take several minutes to complete. Also, you may see some warnings. You can ignore these warnings.
4. Copy the following command and paste it into your terminal. This command creates the connection from Python to Julia.

    ```bash
    python -c "import julia; julia.install(); import diffeqpy; diffeqpy.install()"
    ```

Well done! You have successfully installed RMG-Py on your computer. You can now use RMG-Py.