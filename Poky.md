> As Poky is an integration repository (built using a tool called combo-layer), patches against the various components should be sent to their respective upstreams:
>  
> bitbake:  
>     Git repository: http://git.openembedded.org/bitbake/  
>     Mailing list: bitbake-devel@lists.openembedded.org  
>
> documentation:  
>    Git repository: http://git.yoctoproject.org/cgit/cgit.cgi/yocto-docs/  
>    Mailing list: docs@lists.yoctoproject.org  
>
> meta-poky, meta-yocto-bsp:  
>    Git repository: http://git.yoctoproject.org/cgit/cgit.cgi/meta-yocto(-bsp)  
>    Mailing list: poky@lists.yoctoproject.org  
> 
> Everything else should be sent to the OpenEmbedded Core mailing list.  If in doubt, check the oe-core git repository for the content you intend to modify. Before sending, be sure the patches apply cleanly to the current oe-core git repository.  
> 
>    Git repository: http://git.openembedded.org/openembedded-core/  
>    Mailing list: openembedded-core@lists.openembedded.org  
>
> Note: The scripts directory should be treated with extra care as it is a mix of oe-core and poky-specific files from meta-poky.
