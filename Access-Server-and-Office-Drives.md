# Connecting to Office and Server Drives

These instructions are currently only relevant to Windows

## For Windows - Installation

### SSHFS-Win

Option 1:

- Open Powershell and enter the following command:

```console
winget install WinFsp.WinFsp; winget install SSHFS-Win.SSHFS-Win
```

Option 2:

- Install the latest version of  [WinFsp](https://github.com/winfsp/winfsp/releases/tag/v1.12.22339)

- Install the latest version of [SSHFS-Win](https://github.com/winfsp/sshfs-win/releases). Choose the x64 or x86 installer according to your OS architecture

### SSHFS-Win Manager (GUI)

- Once SSHFS-Win is installed, download [the lastest setup](https://github.com/evsar3/sshfs-win-manager/releases/latest) from the releases section and install it.

## For Windows - Set Up

### SSHFS-Win Manager

#### The main screen will be similar to this:

<img src=https://user-images.githubusercontent.com/1992754/179056109-a0df5872-f187-40b1-895c-9ef57abd5fe7.png>

#### Click 'Add Connection' to add your office or server drive. The following prompt will appear:

<img src=https://user-images.githubusercontent.com/1992754/179056126-0f767346-fe93-48fc-9ceb-3514b0b7b386.png>

<h3 align="center">Settings to enter</h3>

Name: *You can write any name you want*

IP/Host: *Here you provide the server address*

- **Zeus**: `zeus.technion.ac.il`

- **Atlas**: `tech-ui02.hep.technion.ac.il`

- **Office**: `This is from 'hostname -I'`

User: *This username is based upon the server you are logging into*

Authentication Method: Password

Password: *The password you use to log in to the serving*

Remote: *Remote is useful if you want to make sure you go straight to your folder rather than the root folder*

- **Zeus**: `/home/<your_username>/`

- **Atlas**: `/storage/ce_dana/<your_username>/`

- **Office**: `/home/<your_username>/`

Save your settings you have entered.

#### Explore Mounted Drive

<img src=https://user-images.githubusercontent.com/1992754/179056142-3d368a65-f9c6-4232-86d6-bb8db6eff556.png>