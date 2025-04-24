### Labs

`Docker image` is an OS within an OS.

`Docker image` is cheap, typically you create one per task and then delete:
  * it can be downloaded, or created from a `Dockerfile` script on any OS (Linux, Windows, Mac), best to have it on Linux OS, never worked with Docker on Windows
    * docker image can be hosted/versioned on the docker hub (like git repos on github)
    * can be created with use of `Dockerfile`

We may have a few docker images:

1. `Docker image` with yocto for building artifacts (SW stack)
  * docker with yocto is "large", typically 50G
  * will we have arm ds licenses for each user?

2. `Docker image` with the labs, arm ds
  * or it could be the one large composite image

Will we have a Linux sever to run the labs?