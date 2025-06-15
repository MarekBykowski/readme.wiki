### Download and install ARM AEM

Download the ARM AEM from https://developer.arm.com/Tools%20and%20Software/Fixed%20Virtual%20Platforms/Arm%20Architecture%20FVPs. At the time of writing up this article the latest available version was 11.29_27
```
cd ~/Downloads
wget https://developer.arm.com/-/cdn-downloads/permalink/FVPs-Architecture/FM-11.29/FVP_Base_RevC-2xAEMvA_11.29_27_Linux64.tgz
```

Extract and install
```
cd ~/Downloads
mkdir ./FVP_Base_RevC-2xAEMvA_11.29_27_Linux64; tar xzvf FVP_Base_RevC-2xAEMvA_11.29_27_Linux64.tgz -C ~/Downloads/FVP_Base_RevC-2xAEMvA_11.29_27_Linux64
```

### Build and run BSP on ARM AEM

Clone `meta-arm` and `poky`
```
cd <your_path>
git clone -b arm-aem-scarthgap https://github.com/MarekBykowski/meta-arm.git
git clone -b arm-aem-scarthgap https://github.com/MarekBykowski/poky.git
```

Build
```
cd <your_path>/poky
source oe-init-build-env arm-aem-build
bitbake core-image-minimal
```

Run
```
cd <your_path>/poky
source oe-init-build-env arm-aem-build
./run.sh
```

![image](https://github.com/user-attachments/assets/f46b520a-efbc-47f5-98bc-1697034002dc)

### See all the params of the model

`FVP_Base_RevC-2xAEMvA --list-params` yields the [all the params of the model](files/FVP_Base_RevC-2xAEMvA_params)

### Migration of the SW stack of fvp-base to support armv9

As of now the Yocto folks do not support armv9. And have no plans as of now.

https://lists.yoctoproject.org/g/meta-arm/topic/107945635#msg5965

My off work project is to add it in.

### Building for other FastModels platforms.

To build the SW components for fvp_base and/or foundation_armv8 (jointly reffered to as FastModels) follow [README](https://github.com/MarekBykowski/landing-teams-working-arm-arm-reference-platforms-manifest/blob/master/README.md). It is been bit obsolete now, so not sure what works, doesn't, is isn't available from there.


### References

https://arm-reference-solutions-docs.readthedocs.io/en/tc2-2022.08.12/docs/aemfvp-a/index.html