## Taisun ![Taisun](http://taisun.io/img/TaisunSmall.png)

http://taisun.io

  + [Pulling from Dockerhub](#pulling-from-dockerhub)
  + [Launching a container](#launching-a-container)

While the primary purpose of container management for Taisun comes in the form of the [Stacks](./Stacks) you can also perform basic image pulling and container launching from the "Images" tab of Taisun. 

#### Pulling from Dockerhub

To grab an image from Dockerhub click on the DockerHub button on the "Images" tab: 

![](https://gitlab.com/thelamer/taisun/uploads/ef01b67bda538ac5b9de8f9f2a3c9e25/dockerhub.png)

Due to how the Dockerhub API works you will need to search for an image, in this example we will look for ubuntu: 

![](https://gitlab.com/thelamer/taisun/uploads/f20882a76f7783e3a09cfcbd705893a3/ubuntusearch.png)

After clicking on the Pull button for the image you want, you will see a full description for the image in question: 

![](https://gitlab.com/thelamer/taisun/uploads/1875b77ff7571809d6e12992c9ffd352/ubuntudesc.png)

From this window you can pull the latest image or browse all of the tags affiliated with the container, for this example lets pull the zesty tag: 

![](https://gitlab.com/thelamer/taisun/uploads/f3d3b11346822297a3428ec44b22352a/zesty.png)

Once the pull is completed you can close the status window:

![](https://gitlab.com/thelamer/taisun/uploads/656f3c290b957b67d77d37a5bce84984/pullzesty.png)

You will now see the image available for launch in the "Local Images" tab of this interface: 

![](https://gitlab.com/thelamer/taisun/uploads/03f762e07881b3ac6838cb3941f3f6bc/imageszesty.png)


#### Launching a container

As of the writing of this document the non Stack container management is not completed. There is a Portainer stack available for more complex single container management. 

https://portainer.io/

For now we highly recommend launching/managing from there for non stack resources, but Taisun v0.4 does provide a simple launcher in the form of a stack template: 

![](https://gitlab.com/thelamer/taisun/uploads/c53f385ba79df78b64398c32602fb6c7/launch.png)

From here you can pass most of the basic settings you would in a normal Docker run command. 

But for example these are the advanced options in Portainer: 

![](https://gitlab.com/thelamer/taisun/uploads/e49309442cae1e541d7845a8ecaa02ee/portainer.png)

Much more verbose options than those presented in Taisun. 