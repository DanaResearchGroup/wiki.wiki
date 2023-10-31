# Installing ARC

This page will guide you through the process of installing ARC on your computer. ARC is a Python package that allows you to run ARC on your computer.

## Downloading ARC

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Change to the Code directory:

    ```bash
    cd ~/Code
    ```
3. We have two options for installing ARC. You can either use HTTPS or SSH. We recommend using SSH because it allows you to push and pull code from GitHub without having to enter your username and password every time.

    [**Option 1: SSH**] Clone the ARC repository using SSH:

    ```bash
    git clone git@github.com:ReactionMechanismGenerator/ARC.git
    ```

    [**Option 2: HTTPS**] Clone the ARC repository using HTTPS:

    ```bash
    git clone https://github.com/ReactionMechanismGenerator/ARC.git
    ```

## Installing ARC Environment

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Go to the ARC directory:

    ```bash
    cd ~/Code/ARC
    ```

3. Create the ARC environment:

    ```bash
    mamba env create -f environment.yml
    ```

4. Activate the environment:

    ```bash
    conda activate arc_env
    ```

## Modify .bashrc

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Open the `.bashrc` file:

    ```bash
    nano ~/.bashrc
    ```

3. Add the following line to the end of the file:

    ```bash
    export PYTHONPATH=$PYTHONPATH:~/Code/ARC
    ```

4. Press `Ctrl+X` to exit.
5. Press `Y` to save the changes.
6. Press `Enter` to confirm the file name.

## Install Additional Environments (Optional)

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Go to the ARC directory:

    ```bash
    cd ~/Code/ARC
    ``` 

3. Run the make command:

    ```bash
    make install-all
    ```

4. This will install all additional environments. This can take a fair amount of time, so be patient.