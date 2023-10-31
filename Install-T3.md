# Installing T3

This page will guide you through the process of installing T3 on your computer. T3 is a Python package that allows you to run T3 on your computer. We will be using T3 to run ARC and RMG-Py.

It is the quickest of the three softwares to install.

## Downloading T3

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Change to the Code directory:

    ```bash
    cd ~/Code
    ```
3. We have two options for installing T3. You can either use HTTPS or SSH. We recommend using SSH because it allows you to push and pull code from GitHub without having to enter your username and password every time.

    [**Option 1: SSH**] Clone the T3 repository using SSH:

    ```bash
    git clone git@github.com:ReactionMechanismGenerator/T3.git
    ```

    [**Option 2: HTTPS**] Clone the T3 repository using HTTPS:

        ```bash
        git clone https://github.com/ReactionMechanismGenerator/T3.git
        ```

## Modifying .bashrc

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Open the `.bashrc` file:

    ```bash
    nano ~/.bashrc
    ```
3. Add the following line to the end of the file:

    ```bash
    export PYTHONPATH=$PYTHONPATH:~/Code/T3
    ```
4. Press `Ctrl+X` to exit the file.
5. Press `Y` to save the changes.
6. Press `Enter` to confirm the filename.

## Installing T3 Environment

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Go to the T3 directory:

    ```bash
    cd ~/Code/T3
    ```
3. Create the T3 environment:

    ```bash
    mamba env create -f environment.yml
    ```
4. Activate the environment:

    ```bash
    conda activate t3_env
    ```
