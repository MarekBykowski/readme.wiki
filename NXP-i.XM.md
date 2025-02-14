## i.MX 93 EVK platform & i.MX 93 QSB platform

i.MX 93 EVK platform https://www.nxp.com/doc/IMX93EVKQSG  
i.MX 93 QSB platform https://www.nxp.com/docs/en/user-guide/IMX93QSBQSG.pdf  

## i.MX Yocto Project User Guide

https://www.nxp.com/docs/en/user-guide/IMX_YOCTO_PROJECT_USERS_GUIDE.pdf

### Yocto i.MX manifest

https://github.com/nxp-imx/imx-manifest

default branch: `imx-linux-scarthgap`  
latest manifest file on that branch: `imx-6.6.52-2.2.0.xml`

Note https://github.com/nxp-imx/imx-manifest contains other branches and other manifest files on these branches but the above seem the latest and preferred. 

```
git clone https://gerrit.googlesource.com/git-repo
./git-repo/repo init -u https://github.com/nxp-imx/imx-manifest -b imx-linux-scarthgap -m imx-6.6.52-2.2.0.xml
./git-repo/repo sync
```