# What is RClone?

`RClone` is a software that allows the syncing of files between remote and local servers and cloud storages, such as Onedrive, Dropbox, Google Drive and even university servers (Zeus/Atlas)

This means one can have multiple Dropboxes synced whilst also connecting to Onedrive and another service. It is a powerful tool.

The list of providers it can connect to are located [here](https://rclone.org/#providers)

# Downloading RClone

In order to download RClone on linux, there are a couple of ways, as described [here](https://rclone.org/downloads/)
However, one can run this command in their terminal:

```bash
sudo -v ; curl https://rclone.org/install.sh | sudo bash
```

If you do not have access to `sudo` then you can simply download the zip version which is portable version of RClone (meaning it can be moved around and doesn't need installation or admin privileges). Again, to find the zip, please go to the aforementioned link (see image for which link to click)
![image](https://i.imgur.com/E8cQN7s.png)


# Installation

Installation is straightforward. If you did the terminal command mentioned before you can continue to the next step.

If you downloaded the zip then unzip the folder with the command `unzip`

An example is shown here (this also could theoretically be run as it always points to the latest version):

```bash
curl -O https://downloads.rclone.org/rclone-current-linux-amd64.zip
unzip rclone-current-linux-amd64.zip
```

Once unzipped, you should change the permissions.

```
chmod 755 ./rclone-*-linux-amd64
```

Then you should add the alias rclone to your `.bashrc`

`alias rclone="/path/torclone-*-linux-amd64/rclone`

Then re-source your `.bashrc`

# Setting up RClone

Now it is recommended to utilise the command line version of `rclone` when setting up - `rclone config` but for the sake of ease and visual clarity we will do the web gui version.

```bash
nohup rclone rcd --rc-web-gui --rc-no-auth --log-file=~/rclone-webgui.log > /dev/null 2>&1 &
```

This shall open up the web version as seen:

![webgui](https://i.imgur.com/d6FYv7S.png)

Click on the `Configs` tab on the left hand side - Here you will see the configurations you have (or lack of) for cloud storages you have created.

Click `Create a New Config` to begin. You will be greeted with this page:

![step1](https://i.imgur.com/8fDf0Ph.png)

Here you will provide a personal name for the configuration (make it something that describes the cloud storage) and then you select the cloud storage provider. For my example I will be doing Microsoft OneDrive

![monedrive](https://i.imgur.com/gnz9dQ6.png)

Click `Next`.

You will then be on `Set up Drive`. This should be untouched.

![step2](https://i.imgur.com/gnz9dQ6.png)

Click `Next` - This will then open up a login page to OneDrive. When you have selected/written in your account and logged in to OneDrive it will ask you if you are trying to connect `rclone`. The answer is `Yes`. When it works you will see:

![success](https://i.imgur.com/J8ghyyF.png)

Go back to the `rclone` tab in your webbrowser - it should now be back on the dashboard. You can then check your `Configs` again to see your configuration saved.

![savedconfig](https://i.imgur.com/uSJ2P1B.png)


Done! Repeat this for other cloud services you need.

# Explorer

The web gui also allows for exploring your OneDrive etc. in the gui itself.

![explorer](https://i.imgur.com/SWniaeX.png)

So, there you can select the name of the conifguration you want to explore and then click `Open`.

However, I realise this is not exactly what is wanted so please refer to the `Mounts` section

# Mounts

So, how do we get the configuration, or rather the cloud storage, to show up in our `File Explorer`

This is the `File Explorer`:

![fileexplorer](https://phoenixnap.com/kb/wp-content/uploads/2023/07/nautilus-command-and-file-manager-opened.png)

So, we need to go to the `Mounts` tab on the left hand side of the `RClone` web gui!

![mounts](https://i.imgur.com/EJTrWlB.png)

Click `Create new mount`.

You should then see a pop up of a lot of green ticks and settings that are overwhelming. That is fine. For this, you will just need to provide the name of the remote.

![Imgur](https://imgur.com/jHgEF38.png)

Click `Open` and then it will provide you to enter a mount point. I provided
`/home/calvin/mnt/onedrivepersonal/` but you may put it wherever you like. **!! PLEASE ENSURE THAT THE FOLDER YOU PUT IT IN EXISTS!!** 

You should then see `Success!` show up at the top right of the gui. 

You can then go to your `File Explorer` and navigate to the mount point (mine was `/home/calvin/mnt/onedrivepersonal/`) and viola! Everything should be there!

# Persisting Mounts

So unfortunately, when mounting via the webgui it isnt a long term solution because it does not persist once you close the webgui (terribly annoying).

What you can do is either create an alias in the `.bashrc` or make a system servive - First option requires you to run the alias every time you reboot/restart the PC and the second is a bit more complicated but it will mount the drives everytime you start your PC.

## Bashrc Alias

So here is an example of my commands in my `.bashrc`

```bash
alias zmount='rclone mount zeus: ~/mnt/zeus \
  --vfs-cache-mode full \
  --vfs-cache-max-size 5G \
  --vfs-cache-max-age 1h \
  --dir-cache-time 2m \
  --attr-timeout 1s \
  --poll-interval 30s \
  --daemon'

alias zumount="pkill -f 'rclone mount zeus:'; fusermount3 -uz ~/mnt/zeus"
```

What you can do for yours is change the name of the alias (`zmount` and `zumount`) to whatever fits yours. Then where you see `mount zeus` for both, change it to the config name you create (like how mine was `OneDrive_Personal`). Then, you change `~/mnt/zeus` to wherever you want it mounted - for example as before `/home/calvin/mnt/onedrivepersonal/`. Eventually, it should look like this (if we were to do my changes)

```bash
alias omount='rclone mount OneDrive_Personal: /home/calvin/mnt/onedrivepersonal/ \
  --vfs-cache-mode full \
  --vfs-cache-max-size 5G \
  --vfs-cache-max-age 1h \
  --dir-cache-time 2m \
  --attr-timeout 1s \
  --poll-interval 30s \
  --daemon'

alias oumount="pkill -f 'rclone mount OneDrive_Personal:'; fusermount3 -uz /home/calvin/mnt/onedrivepersonal/"
```

Note, the `oumount`/`zumount` is a way to unmount essentially the drive if you ever decide to do that.