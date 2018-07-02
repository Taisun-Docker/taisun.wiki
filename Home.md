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
-p 3000:3000 \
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
-p 3000:3000 \
-p 8000:8000 \
-v /var/run/docker.sock:/var/run/docker.sock \
taisun/webapp:latest.dev
```
Taisun will be available by accessing: 

http://localhost:3000

There is also a web based IDE using Cloud9 Core https://github.com/c9/core running on: 

http://localhost:8000

This can be used for making custom modifications of the project and committing pull requests. 