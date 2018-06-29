## Taisun ![Taisun](http://taisun.io/img/TaisunSmall.png)

http://taisun.io

Taisun provides pre-configured development Docker containers with basic languages and tools installed. 

There are currently two types of Web based environments: 

* Cloud9- Cloud9 is an amazing web based development platform. It adds terminal access , file browsing, and more to the already great Ace editor https://github.com/c9/core . 
* VDI- Short for virtual desktop infrastructure , this is a full Ubuntu Linux Desktop with code editors and development tools. 

Launching and accessing development containers is available from the "Developer" menu of Taisun. 

  * [Cloud9](#cloud9)
  * [VDI](#vdi)
- [Appendix](#appendix)

### Cloud9

For this example we are going to launch a Cloud9 Development container for the Taisun project: 

![](https://gitlab.com/thelamer/taisun/uploads/47757ffa07146f5be7516e8722bb9f98/taisunlaunchcloud9.png)

Where: 

* Port 8010 will be used on the Taisun host for accessing the Cloud9 interface
* Port 3010 on the host will forward to port 80 inside the container. 
* We will expose the Host level Linux docker socket to the container so the application can use Docker. 

Once running you can click on the Launch button in Taisun to access Cloud9:

![](https://gitlab.com/thelamer/taisun/uploads/075f23cc8c18d82a9677879a8afb28b7/taisunrun.png)

You will be greeted with a screen to set your username. This is needed to leverage the collaboration features of Cloud9, multiple people can hop into this endpoint and work together on the same project with shared terminals and editor windows. 

![](https://gitlab.com/thelamer/taisun/uploads/21594e56d1174fe63fdd096111a52627/setuser.png)

Once Cloud9 loads up because this is a NodeJS project our first order of business will be to install packages via NPM in the terminal: 

```
npm install
```

![](https://gitlab.com/thelamer/taisun/uploads/1260a6185f97e0cb6052aaca0454c130/interfacecloud9start.png)

We can then start the application using nodemon to monitor file changes: 

```
nodemon app.js
```

![](https://gitlab.com/thelamer/taisun/uploads/a1d4be958c5c5629312db785ae18355b/startappcloud9.png)

You can now open a new tab and access:(for this example port 3010)

http://taisunHost:3010

Seeing the application being developed. 

With nodemon anytime there is a change to any javascript files in the repo it will automatically reload the application: 

```
[nodemon] restarting due to changes...
[nodemon] starting `node app.js`
listening on *:80
Starting guacamole-lite websocket server
WoguASLqEBPEYLQDAAAA connected time=1513065141042
```

From here you can open more files or terminals and should have all the tools you need to make changes to your application. 

Once you are satisfied you have access to command line git for commiting and pushing changes to your repository: 

```
git add .
git commit -m 'my first taisun commit'
git push origin yourbranch
```

For more on CLI git there is a good cheatsheet here: 

https://education.github.com/git-cheat-sheet-education.pdf

Since we also exposed the Docker socket to this container we can also run docker commands to build and deploy from our current directory IE: 

```
docker build -t mytestapp .
```

### VDI

For this example again we are going to be using the Taisun application as an example:

![](https://gitlab.com/thelamer/taisun/uploads/4b0d1cbb326bedbb80a785a918dcbf7b/vdilaunchoptions.png.png)

Where: 

* Port 3011 on the host will forward to port 80 inside the container. 
* We will expose the Host level Linux docker socket to the container so the application can use Docker. 

Once running you can click on the Launch button in Taisun to access the VDI:

![](https://gitlab.com/thelamer/taisun/uploads/a0053f3b594a949ff0c4a9212a7e6c63/vdilaunch.png)

Here like with Cloud 9 we will open up a "Terminal Emulator" and install our packages and start the application: 

```
cd Taisunvdimode
npm install
sudo nodemon app.js
```

![](https://gitlab.com/thelamer/taisun/uploads/81e89ad6690a0b1780583e6951144fcf/vdistart.png)

With a Linux desktop you can choose what IDE to use for example for Sublime: 

![](https://gitlab.com/thelamer/taisun/uploads/f4f33876766adb5973fbb2492c6e486c/sublime.png)

Any changes made to the code will restart the application:

```
[nodemon] restarting due to changes...
[nodemon] starting `node app.js`
listening on *:80
Starting guacamole-lite websocket server
WoguASLqEBPEYLQDAAAA connected time=1513065141042
```

Once you are satisfied with your changes you have access to command line git for commiting and pushing changes to your repository: 

```
cd Taisunvdimode
git add .
git commit -m 'my first taisun commit'
git push origin yourbranch
```

For more on CLI git there is a good cheatsheet here: 

https://education.github.com/git-cheat-sheet-education.pdf

Since we also exposed the Docker socket to this container we can also run docker commands to build and deploy from our current directory IE: 

```
docker build -t mytestapp .
```

## Appendix

This just barely scratches the surface on using these containers to develop your application. It is important to note that these containers will stay in the state you leave them as long as your server stays online.

For example you can start working on a project from home , close your tab and make a run to the local coffee shop. Using the remote access gateway [Remote Access](./Usage/Gateway) hop right back in and continue where you left off. 

Given you are in a full Linux Desktop or for Cloud9 have root level CLI access to a contained development environment you can: 

* Install or remove system level applications
* Build docker containers and push to DockerHub or another registry
* Commit and push to your Github repository while having a live testing environment