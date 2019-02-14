## Taisun ![Taisun](http://taisun.io/img/TaisunSmall.png)

http://taisun.io

- [With Hyper-V (Windows 10 Pro+)](#with-hyper-v-windows-10-pro)
- [No Hyper-V (Windows 10 Home or Windows 7)](#no-hyper-v-windows-10-home-or-windows-7)
  * [Docker Toolbox installation:](#docker-toolbox-installation)

## With Hyper-V (Windows 10 Pro+)

If you have a Windows 10 Professional or above installation that supports Hyper-V you can install the Docker for windows package from here: 

https://store.docker.com/editions/community/docker-ce-desktop-windows

No special options need to be specified during installation, after the installation is complete open the application from your desktop: 

![](https://gitlab.com/thelamer/taisun/uploads/cdb40ecda5952805748cbe9e80ff8255/icon.png)

If this is the first time you are using Hyper-V you will be prompted to enable and reboot your machine: 

![](https://gitlab.com/thelamer/taisun/uploads/8a161ad71dff25649c33aafad30a938f/hyperv.png)

After a reboot again run "Docker for Windows" from your desktop. 

Once running open up a PowerShell window and execute the following command: 

```
docker run --name taisun -d -p 3000:3000 -v /var/run/docker.sock:/var/run/docker.sock linuxserver/taisun:latest
```

The Taisun application will be accessible at: 

http://localhost:3000



## No Hyper-V (Windows 10 Home or Windows 7)

Before getting started you should know while it is possible to run this application on Windows Home it was designed with a Linux Host in mind, the only current installation method makes use of Docker Toolbox (https://www.docker.com/products/docker-toolbox) to spinup a Docker host inside of VirtualBox on your machine. 

Features like the remote gateway and accessing the Taisun application outside of your local machine will require a basic understanding of networking and disk mounting between Windows/VirtualBox. 

### Docker Toolbox installation:

Complete instructions here https://docs.docker.com/toolbox/toolbox_install_windows/

On your machine download and run https://download.docker.com/win/stable/DockerToolbox.exe

When Prompted select "Custom Installation" and remove the options for extras like KiteMatic and Compose: 

![](https://gitlab.com/thelamer/taisun/uploads/a07fd5511cb6e1921d162211db96f056/toolboxinstall2.png)

During installation you will prompted with warnings regarding Oracle Corporation permissions. This is normal, with the VirtualBox installation it will be creating some network adapters for the VM to run on its own network:

![](https://gitlab.com/thelamer/taisun/uploads/512dd433ede36d83b63e0957b285a47b/options2.png)

When Installation is complete open the QuickStart Terminal on your Desktop:

![](https://gitlab.com/thelamer/taisun/uploads/c0a058ecd6fb7ca5a2562954b521aab9/QuickStart.png)

![](https://gitlab.com/thelamer/taisun/uploads/a274bf3a03e264563d16ec8f03875502/term1.png)


Paste the following command in this terminal:

```
docker run --name taisun -d -p 3000:3000 -v /var/run/docker.sock:/var/run/docker.sock linuxserver/taisun:latest
```

You should see a UUID as an output: 

![](https://gitlab.com/thelamer/taisun/uploads/4f34d1c5a97ea2af3c85559a0f4a0e2e/term2.png)

You can now access http://192.168.99.100:3000 and should see the Taisun application and your running container: 

![](https://gitlab.com/thelamer/taisun/uploads/be38513a28ea32b6ece99e343d193d3b/window.png)

Again keep in mind this Virtual Machine where this container is running is inside of an isolated network on your Windows machine. To forward ports to access this outside of your network you will need to take a look at advanced configuration for VirtualBox machines: 

https://www.virtualbox.org/manual/ch06.html#natforward

And to access volumes on your windows Host you will need to bind them, by default Docker Toolbox will bind your "C:\Users" folder to the Linux equivalent of "/c/Users" if you need to launch containers with volumes outside of this directory take a look here regarding volume binding: 

https://www.virtualbox.org/manual/ch04.html#sharedfolders