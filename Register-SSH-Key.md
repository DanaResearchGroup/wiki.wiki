# Registering SSH Key with GitHub

What is SSH? SSH stands for Secure Shell. It is a cryptographic network protocol that allows you to securely connect to a remote computer. We will use SSH to connect to GitHub. This will allow us to push and pull code from GitHub without having to enter our username and password every time.

## Generating an SSH Key (Linux)

These instructions have been adapted from [GitHub's documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

1. Open a terminal window by pressing `Ctrl+Alt+T` or by clicking the terminal icon in the taskbar.
2. In the terminal, paste the following command and press `Enter`:

    ```bash
    ssh-keygen -t ed25519 -C "
    ```

3. This will prompt you to enter a file in which to save the key. Press `Enter` to accept the default location.
4. After pressing `Enter`, you will be prompted to enter a passphrase. You can enter a passphrase or leave it blank. If you leave it blank, **you will not be prompted to enter a passphrase when connecting to GitHub.** Therefore, this is the recommended option.
5. After entering a passphrase (or leaving it blank), you will see the following output:

    ```bash
    Generating public/private ed25519 key pair.
    Enter file in which to save the key (/home/username/.ssh/id_ed25519):
    Enter passphrase (empty for no passphrase):
    Enter same passphrase again:
    Your identification has been saved in /home/username/.ssh/id_ed25519
    Your public key has been saved in /home/username/.ssh/id_ed25519.pub
    The key fingerprint is:
    SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx username@computername
    The key's randomart image is:
    +--[ED25519 256]--+
    |                 |
    |                 |
    |                 |
    |                 |
    |                 |
    |                 |
    |                 |
    |                 |
    |                 |
    +----[SHA256]-----+
    ```

6. You can now add your SSH key to the SSH agent. Run the following command:

    ```bash
    eval "$(ssh-agent -s)"
    ```

    You should see the following output:

    ```bash
    Agent pid 12345
    ```

7. Add your SSH private key to the SSH agent. Run the following command:

    ```bash
    ssh-add ~/.ssh/id_ed25519
    ```

## Adding SSH Key to GitHub

1. Copy your SSH public key to the clipboard. Run the following command:

    ```bash
    cat ~/.ssh/id_ed25519.pub | xclip -selection clipboard
    ```

2. Go to [github.com](github.com) and log in to your account.
3. Click your profile picture in the top right corner and click "Settings".
![GitHub](https://docs.github.com/assets/images/help/settings/userbar-account-settings.png)
4. In the sidebar, click "SSH and GPG keys".
5. Click "New SSH key".
6. In the "Title" field, enter a descriptive name for your SSH key. For example, you could enter "My Computer Office".
7. In the "Key" field, paste your SSH public key.
8. Click "Add SSH key".
9. If prompted, enter your GitHub password.
10. Now, we should test that the SSH key is working. Open a terminal window and run the following command:

    ```bash
    ssh -T git@github.com
    ```

    You may see a warning that looks like this:

    ```bash
    The authenticity of host 'github.com (IP ADDRESS)' can't be established. 
    ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU. 
    Are you sure you want to continue connecting (yes/no)?
    ```

    Type `yes` and press `Enter`.
    You should see the following output:

    ```bash
    Hi username! You've successfully authenticated, but GitHub does not provide shell access.
    ```

    If you see this output, you have successfully registered your SSH key with GitHub.
11. :exclamation:***Note:***:exclamation: **This step should only be done if you have git cloned using HTTPS. If you have cloned using SSH, you can skip this step.**
If you would like to use SSH instead of HTTPS for all GitHub repositories, run the following command:

    ```bash
    git config --global url."
    ```

You can now push and pull code from GitHub without having to enter your username and password every time.

