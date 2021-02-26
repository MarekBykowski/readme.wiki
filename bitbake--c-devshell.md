1. https://docs.yoctoproject.org/dev-manual/common-tasks.html#using-a-development-shell  
2. `bitbake -c devshell linux-yocto`
3. Then `make <unit.o>`
4. `cd ${WORKDIR}/temp` and run task `run.do_compile`
5. Exit devshell. Find dependency for next-task to run thr `bitbake -g linux-yocto`. For this case it resulted in necessity to run `bitbake -c install linux-yocto`