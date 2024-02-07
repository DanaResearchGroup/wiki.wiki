# Remote Code - VSCode

These instructions require the user to have VSCode (PyCharm requires a Professional License - Speak to Calvin if you want to go that route)

## Download and Install VSCode

VSCode is an open source software that is developed by Microsoft. It can be downloaded [here](https://code.visualstudio.com/download).

Once downloaded, install the software.

## Remote Tunneling (RECOMMENDED)

This is the recommended way to connect to the remote server. This will allow you to run your scripts on the remote server, but have the VSCode interface on your local machine.

## Step 1: Install Remote Tunneling as a Service

You will need to install the following extension on your ***office*** VSCode before proceeding:

[https://marketplace.visualstudio.com/items?itemName=ms-vscode.remote-server](https://marketplace.visualstudio.com/items?itemName=ms-vscode.remote-server)

1. Open the VSCode on the office computer

2. In the VSCode Account menu, select the option **Turn on Remote Tunnel Access**, as seen in the image. You can also do this via the command pallette `(Ctrl+Shift+P)` and typing `Remote Tunneling: Turn on Remote Tunnel Access`.
![Turn on Remote Tunnel Access via the VS Code Account menu](https://code.visualstudio.com/assets/docs/remote/tunnels/tunnel-access.png)

1. It will then prompt you to select either `Turn on for this Session` or `Install as a Service`. Select the latter.

4. You will be prompted to sign in with your GitHub account. This is necessary to authenticate the service. Once you have signed in, you will be able to access your VSCode from anywhere.
![img](https://code.visualstudio.com/assets/docs/remote/tunnels/tunneling-enabled.png)

## Step 2: Accessing VSCode from Home

You will need to install the following extension on your ***home*** VSCode before proceeding:

[https://marketplace.visualstudio.com/items?itemName=ms-vscode.remote-server](https://marketplace.visualstudio.com/items?itemName=ms-vscode.remote-server)

1. Open the VSCode on your home computer

2. Open the command pallette `(Ctrl+Shift+P)` and type `Remote Tunneling: Connect to Remote Server`. You will be prompted to sign in with your GitHub account. This is necessary to authenticate the service.
![img](https://microsoft.github.io/vscode-remote-release/images/remote-tunnels-connect.png)

3. You will then be prompted log into GitHub and will get a list of available tunnels to connect to. Select the tunnel that corresponds to your office computer.
![img](https://microsoft.github.io/vscode-remote-release/images/remote-tunnels-select-tunnel.png)

4. After selecting the tunnel, the window will reload to connect to the remote machine.  Note the remote indicator in the bottom left corner of the window.
![img](https://microsoft.github.io/vscode-remote-release/images/remote-tunnels-connected.png)

5. You can also open a tunnel using the `Remote Explorer` view. This will show you all the available tunnels and you can connect to them from there.
![img](https://microsoft.github.io/vscode-remote-release/images/remote-tunnels-explorer.png)


## Authorising SSH Connection (DEPRECATED)

#### *Windows Users*

Your Windows machine may not have a SSH Keygen installed. To install the SSH Keygen do the following

- Open **Settings**, select **Apps**, then select **Optional Features**.
- Scan the list to see if the **OpenSSH** is already installed. If not, at the top of the page, select **Add a feature**, then:
  - Find **OpenSSH Client**, then select Install
  - Find **OpenSSH Server**, then select Install

This video provides a visual explanation: [https://www.youtube.com/watch?v=g2I6en4Mdjo](https://www.youtube.com/watch?v=g2I6en4Mdjo)

### Create a local SSH key pair

In either your terminal or powershell, enter the following code:

```console
ssh-keygen -t ed25519
```
Keep pressing enter until you are required to write 'yes'

### ***Authorize your Windows machine to connect***
Run one of the following commands, in a local PowerShell window replacing user and host name as appropriate to copy your local public key to the SSH host.

```powershell
$USER_AT_HOST="your-user-name-on-host@hostname"
$PUBKEYPATH="$HOME\.ssh\id_ed25519.pub"

$pubKey=(Get-Content "$PUBKEYPATH" | Out-String); ssh "$USER_AT_HOST" "mkdir -p ~/.ssh && chmod 700 ~/.ssh && echo '${pubKey}' >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```


### ***Authorize your macOS or Linux machine to connect***

After you created the ssh-keys from before, you will then need to run the following two commands:

```console
eval "$(ssh-agent -s)"
```

```console
ssh-add ~/.ssh/id_ed25519
```

Run one of the following commands, in a local terminal window replacing user and host name as appropriate to copy your local public key to the SSH host.
```console
export USER_AT_HOST="your-user-name-on-host@hostname"
export PUBKEYPATH="$HOME/.ssh/id_ed25519.pub"

ssh-copy-id -i "$PUBKEYPATH" "$USER_AT_HOST"
```

## Setting Up VSCode

### Connect Remote SSH

Open this [link](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) and click the 'Install' button. This will prompt your browser to ask you if it is allowed to open VSCode.

Once the extention, Visual Studio Code Remote Development Extension, is installed you will see a 'computer' like image on the left hand side bar of VSCode. Click on it and then click the plus sign near the SSH heading, as seen in the image below:

<center><img src='https://i.imgur.com/PSJpz8l.png'></center>

This will open a prompt in at the top middle where you need to enter the SSH of the server or office you want to connect to.

<center><img src=https://i.imgur.com/FYIDCPp.png></center>

Once you have pressed enter, it will prompt you to choose where to get the SSH key from. Choose the top option (usually the path includes your username for your computer)

You are now connected! Press the refresh button in the 'Remote' heading. This will show you the added remote workstation.

<center><img src=https://i.imgur.com/59Ko4ql.png></center>

Then click the arrow right of the server name and this will open VSCode that is connected to the remote workstation

### VSCode Extensions & Python Interpreter

Once you have finished connecting, you will now need required extensions in order to be able to run your scripts.

#### Recommended Extensions:

When you connect to the remote host, open the integrated terminal inside VSCode (CTRL + SHIFT + ` ). In the terminal, paste the following codes:

```console
code --install-extension chekweitan.compare-view
code --install-extension christian-kohler.path-intellisense
code --install-extension codezombiech.gitignore
code --install-extension donjayamanne.git-extension-pack
code --install-extension donjayamanne.githistory
code --install-extension eamodio.gitlens
code --install-extension fnando.linter
code --install-extension GitHub.vscode-pull-request-github
code --install-extension GrapeCity.gc-excelviewer
code --install-extension ms-python.isort
code --install-extension ms-python.python
code --install-extension ms-python.vscode-pylance
code --install-extension ms-toolsai.jupyter
code --install-extension ms-toolsai.jupyter-keymap
code --install-extension ms-toolsai.jupyter-renderers
code --install-extension ms-toolsai.vscode-jupyter-cell-tags
code --install-extension ms-toolsai.vscode-jupyter-slideshow
code --install-extension ms-vscode.makefile-tools
code --install-extension rioj7.command-variable
code --install-extension rioj7.context-menu-extra
code --install-extension tal7aouy.theme
code --install-extension ziyasal.vscode-open-in-github
code --install-extension bierner.github-markdown-preview
code --install-extension bierner.markdown-checkbox
code --install-extension bierner.markdown-emoji
code --install-extension bierner.markdown-footnotes
code --install-extension bierner.markdown-mermaid
code --install-extension bierner.markdown-preview-github-styles
code --install-extension bierner.markdown-yaml-preamble
```

You may also install additional extensions if you wish. There are a plethora to choose from!

#### Python Interpreter

Whenever you open a folder with your code, for example - RMG-Py folder. You will need to select your Python Interpreter.

- Press CTRL + SHIFT + P

- Type: `Python: Select Interpreter`

- Press Enter

- Select the relevant environment for your code. For example, if you have open RMG-Py, then select `rmg_env`

You are now ready to code and run your scripts!

##### ***Jupyter Notebook***

If you would like to use Jupyter Notebook for your remote SSH, then VSCode comes with an in-built Jupyter Notebook. You can activate Jupyer Notebook as follows:

- While connected to the remote SSH, press the keys CTRL + N

- You will be presented with a new file with the following text:

```text
Select a language, or open a different text editor to get started.
Start typing to dismiss or don't show this again.
```

- Click on `open a different text editor`. You will be presented with 3 options. Select the `Jupyter Notebook` option. 

- Jupyter Notebook will be activated

- At the top right of the page, you can select the kernel you wish to use while coding in Jupyter Notebook