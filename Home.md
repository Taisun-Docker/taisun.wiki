## Taisun ![Taisun](http://taisun.io/img/TaisunSmall.png)

http://taisun.io

Taisun is an application for a Docker enabled device with an emphasis on providing a web based interface for managing a single server.

[Installation](./Installation)
  - [Linux](./Linux)
  - [Windows](./Windows)
  - [Synology DSM](./Synology)

[Usage](./Usage)
  - [Stack Management](./Stacks)
  - [Image Management](./Images)
  - [Virtual Desktops](./VDI)
  - [Remote Access](./Gateway)

[Development](./Development)
  - [Create Stack Templates](./Templates)
  - [Taisun Development](./Taisundev)
  - [Development Containers](./YourApp)

### QuickStart (Linux)

#### Users:

On a Docker enabled host run the following command from cli:
```
sudo docker run --name taisun -d \
--restart always \
-p 3000:3000 \
-v /var/run/docker.sock:/var/run/docker.sock \
linuxserver/taisun:latest
```
Taisun will be available by accessing: 

http://localhost:3000