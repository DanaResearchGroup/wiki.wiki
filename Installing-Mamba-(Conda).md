# Installing Mamba (Conda)

This page will guide you through the process of installing Mamba (Conda) on your computer. Mamba (Conda) is a package manager that allows you to install software and manage environments. We will be using Mamba to install RMG-Py, ARC, T3, and other software.

## Installing Mamba (Conda)

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Run the following commands:

    ```bash
    wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
    bash Miniforge3-$(uname)-$(uname -m).sh
    ```

    The first command downloads the Miniconda installer. The second command runs the installer.
3. Follow the instructions in the installer. You can press `Enter` to accept the default options.
4. You will be prompted to initialize Miniconda. Type `yes` and press `Enter`.
5. Close the terminal window and open a new one.
6. You should now see `(base)` at the beginning of the command prompt. This indicates that you are in the base environment.

## Common Mamba (Conda) Commands

### Creating an Environment

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Run the following command:

    ```bash
    mamba create -n myenv python=3.8
    ```

    This will create a new environment called `myenv` with Python 3.8 installed.
3. You can activate the environment by running the following command:

    ```bash
    conda activate myenv
    ```
4. You can deactivate the environment by running the following command:

    ```bash
    conda deactivate
    ```
5. You can also create an environment from a file:

    ```bash
    mamba env create -f environment.yml
    ```
6. You can also create an environment from a file and specify the name:

    ```bash
    mamba env create -n myenv -f environment.yml
    ```
7. You can also remove an environment:

    ```bash
    mamba env remove -n myenv
    ```
8. You can also list all environments:

    ```bash
    mamba env list
    ```


### Installing Packages

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Activate the environment in which you want to install the package. For example, if you want to install the package in the `myenv` environment, run the following command:

    ```bash
    conda activate myenv
    ```

3. Run the following command to install the package:

    ```bash
    mamba install package
    ```

4. You can also install multiple packages at once:

    ```bash
    mamba install package1 package2 package3
    ```

5. You can also specify the version of the package you want to install:

    ```bash
    mamba install package=1.0.0
    ```

6. You can also install packages from a file:

    ```bash
    mamba install --file requirements.txt
    ```

7. You can also install packages from a channel:

    ```bash
    mamba install -c conda-forge package
    ```

8. You can also install packages from a channel and specify the version:

    ```bash
    mamba install -c conda-forge package=1.0.0
    ```

### Updating Packages

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. Activate the environment in which you want to update the package. For example, if you want to update the package in the `myenv` environment, run the following command:

    ```bash
    conda activate myenv
    ```

3. Run the following command to update the package:

    ```bash
    mamba update package
    ```

4. You can also update multiple packages at once:

    ```bash
    mamba update package1 package2 package3
    ```

5. You can also specify the version of the package you want to update:

    ```bash
    mamba update package=1.0.0
    ```

6. You can also update packages from a file:

    ```bash 
    mamba update --file requirements.txt
    ```
