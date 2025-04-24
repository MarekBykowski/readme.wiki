### Labs

`Docker image` is an OS within an OS.

`Docker image` is cheap, typically you create one per task and then delete:
  * it can be downloaded, or created from a `Dockerfile` script on any OS (Linux, Windows, Mac), best to have it on Linux OS, never worked with Docker on Windows
    * docker image can be hosted/versioned on the docker hub (like git repos on github)
    * can be created with use of `Dockerfile`

We may have a few docker images:

1. Docker image containing yocto for building
  * docker with yocto is "large", typically 50G
  * will we have arm ds licenses for each user?

2. Docker image with the labs containing arm ds
  * could be the same image

We need a (Ubuntu Linux) server to host the docker images.