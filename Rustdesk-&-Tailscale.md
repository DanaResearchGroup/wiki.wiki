# Installing and Using RustDesk

RustDesk is a remote desktop application (developed in Rust) and is a free alternative solution to Anydesk and Teamviewer. Whilst most people will never encounter the free limitation of those two softwares, it is good to know there is an alternative and additionally, the additional software called TailScale can be beneficial in other ways.

Firstly, RustDesk usually connects to the public RustDesk server relay but those ports are blocked at the Technion. You are able to host your own relay server, but again Technion blocks the ports we would need.

Now, the solution is to install TailScale - a mesh VPN that creates a secure, private network between devices regardless of location. What that means is that if your work PC and your home PC and let's say your phone are on their own networks (Technion network, home internet and 5G network), when you turn on TailScale for all three devices, they see each other on the "same network" (you can even designate one as an exit node which means you can use your home network from another location, for example). Another way to think of this is when you are at home and you log into the Harmony app Technion provides so you can connect to Technion services, then you are on the 'same' technion network. TailScale does the same thing.

It should also be mentioned, with the exit node designation, you could make your work PC the exit node and so you could connect to Technion services anywhere in the world without needing to sign into the Harmony app.

## Step 1 - Install TailScale

Here you can find the TailScale downloads for the installer: https://tailscale.com/download - refer to the [Linux section](#linux)

Download the software for your selected OS.

> [!IMPORTANT]
> You must donwload this application on all devices you intend to use RustDesk on

On Windows, you will have an icon in your taskbar that when right clicked will show something like this:
![Imgur](https://imgur.com/x1U57we.png)


And you will also initially for all new devices need to log in to the website and add the device, although I believe this is done semi-automatically when you first install.
![Imgur](https://imgur.com/5E0t9Rq.png)

It must be noted on Linux, the installation and logging/connecting is done via terminal.
### Linux

First, open a terminal and enter the following:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

After installation completes

```bash
sudo tailscale up
```

The output will be a URL that you can use to authenticate your TailScale network (known as tailnet). After you have authenticated, refer the the Machines page on the admin console to confirm it is there.

To find your IP address you can input the following

```bash
tailscale ip -4
```

Finally, you should enable TailScale to start on boot/reboot

```bash
sudo systemctl enable --now tailscaled
sudo systemctl status tailscaled
```


# Step 2. Rustdesk

Now for Rustdesk, it is distributed via Github so the current latest version is found [here](https://github.com/rustdesk/rustdesk/releases/tag/1.4.6). However, it may be better to click this [link](https://rustdesk.com/download) that will always lead you to the latest version.

Select the OS that best suits your machine. Note you will want x86-64 (64 bit) architecture.

--------

After installation you will be greeted by the desktop GUI. You will notice at the bottom that it is attempting to connect to the Rustdesk server relay. Ignore this. It may/may not connect. It does not matter.

![Imgur](https://imgur.com/12rnNpB.png)

You will need to go to settings $\rightarrow$ security.


> [!IMPORTANT]
> This Enabling of Direct IP Access is done on the client PC (the one you want to connect to). You can do it on the host, the one you are on, but it just means from the other PC you can connect to the host.

There you will scroll down until you see the `Security` block and then tick the box `Enable Direct IP Access`. Take note of the port number!

![Imgur](https://imgur.com/Pop0oIM.png)

> [!IMPORTANT]
> On the PC you are connecting to, also set the Password (settings $\rightarrow$ security) to be permanent. You will see the big blue button to Set Permanent Password. Set it.


Please ensure you have Rustdesk on both PCs (like we do with Anydesk/Teamviewer)

# Step 3. Connecting

Now that you have that all set up, on the host PC, the one you are connecting from, you will put in the IP address of the other PC, concatenated with `:PORT_NUMBER`

So for example, if my IP was `102.124.55.96` and my port was `21115` then in the Home section of the Rustdesk GUI, you would enter in `102.124.55.96:21115` and then press Connect. Viola! You should be in.

![Imgur](https://imgur.com/2XLt40A.png)

If you get Connection Reset by Peer then change the Port Number in the settings $\rightarrow$ security, where we ticked the Enable Direct IP Access.

If it cannot connect at all, double check both PCs are connected to Tailscale.

