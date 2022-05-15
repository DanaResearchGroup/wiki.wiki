# Remote Access to Group Computers

Desktop machines owned by the group are set up to allow remote access via `ssh` (secure shell).
To do so, you must have
1. an existing user account on the machine
2. an `ssh` client installed on the machine you are using to perform the remote login
3. access to the [Technion VPN](https://cis.technion.ac.il/en/central-services/communication/off-campus-connection/ssl-vpn/) for off-campus logins

If you need a user account, please contact Mark Fuller, the lab manager.
He will provide you with a username and the machine address.

For those logging in from Windows, please see instructions [here](http://ocean.stanford.edu/courses/ESS141/PuTTY/) for installing the `PuTTY` client.
Follow the instructions to enable X11 forwarding to run graphical applications over `ssh`.
If logging in from Windows, you will need a local X11 server on your Windows computer - one option is [XMing](https://sourceforge.net/projects/xming/).
By running the bundled executable `xlaunch.exe`, you may provide the X server configuration and pass the required parameters to PuTTY for login via `ssh`.

If you encounter a "connection refused" error, you may need to [modify the X11 server settings](https://stackoverflow.com/a/44575703).