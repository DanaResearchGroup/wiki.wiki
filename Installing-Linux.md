# Install Linux (Ubuntu 22.04 LTS)

Welcome to the group and congratulations on your new computer! This page will guide you through the process of installing Linux on your computer. We will be using Ubuntu 22.04 LTS, which is the latest long-term support version of Ubuntu. This means that it will be supported for 5 years, and you will not need to upgrade to a new version of Ubuntu until 2027. There are other newer versions of Ubuntu, but we recommend using the LTS version for stability.

## Installing Ubuntu

We have a USB in the office that contains the Ubuntu installer. If you would like to use it, please ask someone in the office. If you would like to create your own USB, you can follow the instructions below.

### Creating a bootable USB

1. Download the Ubuntu 22.04 LTS ISO file from [here](https://ubuntu.com/download/desktop).
2. Download [Rufus](https://rufus.ie/en/) and run it.
3. Select your USB drive in the "Device" dropdown menu.
4. Click "Select" and choose the Ubuntu ISO file you downloaded.
5. Click "Start" and wait for the process to finish.
6. Restart your computer and boot from the USB drive.

### Installing Ubuntu (with USB)

Ensure that your computer is plugged in and connected to the internet. It must also be off with the USB plugged in prior to starting the installation process.

1. Turn on your computer and press the key to enter the BIOS (usually F2 or F12). You will need a keyboard that is plugged in via USB. - You cannot use a wireless keyboard. The BIOS appears almost immediately after turning on your computer, so you may need to restart your computer if you miss it. :exclamation:***Recommended: Press the key repeatedly as soon as you turn on your computer.***:exclamation:
2. You should see a screen that looks like this:
![BIOS](https://ubuntuhandbook.org/wp-content/uploads/2022/04/jammy-grub.jpg)
Select boot the first menu entry, or the second “safe graphics” if the first entry does not work for your machine.
3. It will automatically boot into the Ubuntu installer. In the first page, choose the language for this wizard and live system. Then:

    * Click “**Try Ubuntu**” to try the live system. There’s a shortcut icon to launch installer again if you decide to install the system on your disk.
    * Or, click “**Install Ubuntu**” to get to next page.
![wizard](https://ubuntuhandbook.org/wp-content/uploads/2022/04/wizard-start.jpg)
4. In the next page, choose your keyboard layout and click “**Continue**”.
![keyboard](https://ubuntuhandbook.org/wp-content/uploads/2022/04/install-selectkeyboard.jpg)
5. Next, you will choose the type of installation you want. We recommend choosing “**Normal installation**” and clicking “**Continue**”. If your computer is connected to the internet, we also recommend checking the box to “**Download updates while installing Ubuntu**” and “**Install third-party software for graphics and Wi-Fi hardware and additional media formats**”.
![install-type](https://ubuntuhandbook.org/wp-content/uploads/2022/04/jammy-wizard-install.jpg)
6. Choose the partition to install Linux. Since this is a brand new computer, you can choose “**Erase disk and install Ubuntu**” and click “**Install Now**”.
![partition](https://ubuntuhandbook.org/wp-content/uploads/2022/04/install-type.jpg)
7. In the next page, choose your location and click “**Continue**”.
![location](https://ubuntuhandbook.org/wp-content/uploads/2022/04/choose-location.jpg)
1. Next, choose your name, computer name, username, and password. 
*We stongly recommend you select* **Require my password to log in**. Then click “**Continue**”.
![user](https://ubuntuhandbook.org/wp-content/uploads/2022/04/setup-account.jpg)
7. Wait for the installation to finish. This may take a while.
![installing](https://ubuntuhandbook.org/wp-content/uploads/2022/04/processing.jpg)
8. When the installation is complete, click “**Restart Now**”. And notice that you need to remove the installation media (USB drive) when the computer restarts.