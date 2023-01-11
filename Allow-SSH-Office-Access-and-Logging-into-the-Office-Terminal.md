# Allow SSH Office Access & Logging into the Office Terminal

These instructions will allow you to log in from any remote computer (assuming you have signed into the Technion VPN - If not, please first complete that [here](https://cis.technion.ac.il/en/central-services/communication/off-campus-connection/ssl-vpn/))

## 1. Install OpenSSH
In a Linux terminal (CTRL + ALT + T), enter the follow line:

```console
sudo apt-get install openssh-server
```

## 2. Enabling SSH
In a Linux terminal (CTRL + ALT + T), enter the following line:
```console
sudo systemctl enable ssh --now
```

## 3. Starting SSH
In a Linux terminal (CTRL + ALT + T), enter the following line:
```console
sudo systemctl start ssh
```

## 4. Allowing SSH
In a Linux terminal (CRL + ALT + T), enter the following line:
```console
sudo ufw allow ssh
sudo ufw enable
sudo ufw status
```

## 5. Acquiring Office Username & IP address 
In a Linux terminal (CTRL + ALT + T), enter the following line:
```console
echo $USER
```
This will provide the username of your office workstation, for example: `joeblogs`
```console
hostname -I
```
This will provide you with an IP address, for example: `132.68.140.218`

## 6. Logging in Remotely
Once you have completed the previous steps, at your remote computer, open up a terminal or powershell
### For Windows
- Press Windows + R
- Type `powershell` and press enter

### For Mac
- Press CMD + Spacebar
- Type `terminal` and press enter

### For Linux
- Press CTRL + ALT + T

----
In the opened terminal/powershell, enter the following based on the details you acquired in Step 5
```console
ssh {usernamne}@{IP}
```



# *Congratulations, you are now logged in!*

