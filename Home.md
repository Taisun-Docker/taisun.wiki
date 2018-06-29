## Taisun ![Taisun](http://taisun.io/img/TaisunSmall.png)

http://taisun.io

Taisun is an application for a Docker enabled device with an emphasis on providing a web based interface for managing a single server.

[Installation](./Installation)
  - [Linux](./Installation/Linux)
  - [Windows](./Installation/Windows)
  - [Synology DSM](./Installation/Synology)

[Usage](./Usage)
  - [Stack Management](./Usage/Stacks)
  - [Image Management](./Usage/Images)
  - [Virtual Desktops](./Usage/VDI)
  - [Remote Access](./Usage/Gateway)

[Development](./Development)
  - [Create Stack Templates](./Development/Templates)
  - [Taisun Development](./Development/Taisun)
  - [Development Containers](./Development/YourApp)

### QuickStart (Linux)

#### Users:

On a Docker enabled host run the following command from cli:
```
sudo docker run --name taisun -d \
-p 3000:80 \
-v /var/run/docker.sock:/var/run/docker.sock \
--restart always \
taisun/webapp:latest
```
Taisun will be available by accessing: 

http://localhost:3000

#### Developers: 

On a Docker enabled host run the following command from cli:
```
sudo docker run --name taisun -d \
-p 3000:80 \
-p 8000:8000 \
-v /var/run/docker.sock:/var/run/docker.sock \
taisun/webapp:latest.dev
```
Taisun will be available by accessing: 

http://localhost:3000

There is also a web based IDE using Cloud9 Core https://github.com/c9/core running on: 

http://localhost:8000

This can be used for making custom modifications of the project and committing pull requests. 