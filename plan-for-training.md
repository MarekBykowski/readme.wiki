### Labs

`Docker image` is an OS within an OS.

`Docker image` is cheap, typically you create one per task and then delete:
  * it can be downloaded, or created in any OS (Linux, Windows, Mac), best to have it on Linux OS, never worked with Docker on Windows
    * `docker image` can be hosted/versioned on the docker hub (like git repos on github) and pulled
    * it can be also created with use of `Dockerfile`

We may have a few docker images:

1. `Docker image` with yocto for building artifacts (SW stack)
  * we will build SW stack there for imx93
  * docker with yocto is "large", typically 50G
  * will we have arm ds licenses for each user?

2. `Docker image` with the labs, arm ds
  * or it could be the one large composite image

Will we have a Linux sever to run the labs?

### Docker under Windows

#### Docker Desktop installation under Windows

https://docs.docker.com/desktop/setup/install/windows-install/  
https://docs.docker.com/desktop/setup/install/windows-install/#install-docker-desktop-on-windows

![image](https://github.com/user-attachments/assets/a985566c-2e10-4bb5-a91f-146826a93f0c)
![image](https://github.com/user-attachments/assets/38acd1c0-14bd-47ae-b9c7-93977d2bdcba)
![image](https://github.com/user-attachments/assets/0da60c31-9f47-4d69-81cb-bfd4aea3a454)
![image](https://github.com/user-attachments/assets/39f5002d-010c-4c19-812a-5a2e7ea7ac48)
skip  
![image](https://github.com/user-attachments/assets/24e0216d-9f98-4ddd-84c9-290dbb448d30)



![image](https://github.com/user-attachments/assets/a9bc29ec-74b9-4667-bb03-bbe6a5108aaa)
