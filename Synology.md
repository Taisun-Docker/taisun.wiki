## Taisun ![Taisun](http://taisun.io/img/TaisunSmall.png)

http://taisun.io

  * [Installing Docker](#installing-docker)
  * [Running the Taisun Application](#running-the-taisun-application)

### Installing Docker

The Synology OS supports installing Docker through the web based DSM. In order to install docker click on package center: 

![](https://gitlab.com/thelamer/taisun/uploads/a033f4a74a6ab29c4572ca097912b4e0/packagemanager.png)

Search for Docker and click install:

![](https://gitlab.com/thelamer/taisun/uploads/93b4e2aad4daefa34088e43d20be63d9/installdocker.png)

### Running the Taisun Application

You cannot use the DSM to run the Taisun Docker container as it needs to be linked to the root level Docker socket. In order to run the application properly you will need to run it via SSH access. 

First open the DSM control panel and click on "Terminal & SNMP" under advanced settings: 

![](https://gitlab.com/thelamer/taisun/uploads/e55c7b28c3b26252503114090e093d20/terminalsettings.png)

Then check "Enable SSH service" and apply:

![](https://gitlab.com/thelamer/taisun/uploads/989f02a8198e94322b3e170008ba0d0a/enablessh.png)

Once SSH access is enabled you will be able to SSH to your DiskStation using putty (https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) :

![](https://gitlab.com/thelamer/taisun/uploads/ad70f42f4ff0e484ee073634e1c42234/puttylogin.png)

Replace the 192.168.10.19 here with your IP and click Open. 

Once connected you will be prompted for your username and password. Enter the same credentials you use to login to the DSM web interface. 

Once logged in run the following command to start a Taisun Container: 

```
sudo docker run -d \
  --name=taisun \
  -p 3000:3000 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --restart unless-stopped \
  linuxserver/taisun
```
You will be prompted for a password , enter your DSM password here. 

![](https://gitlab.com/thelamer/taisun/uploads/a691b12f89ff56312079b782934e6c0d/putty1.png)

The container will need to download and be started, once completed you should see a window like this:

![](https://gitlab.com/thelamer/taisun/uploads/7b721857dccb66f6c4286ce772b19547/putty2.png)

You can close this putty window and access the Taisun application using the URL:

http://TheIPofyourDiskStation:3000

From the Taisun application you should be able to manage all aspects of your Docker containers.
