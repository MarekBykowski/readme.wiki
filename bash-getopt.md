```
#!/bin/bash

BUILD=false                                           
RUN=false                                             
                                                     
usage() {                                             
        echo "$0 --build|--run"                       
}                                                     
                                                      
opts=$(getopt -o br --long build,run -n $0 -- "$@")   
if [[ $? -ne 0 ]]; then                               
        usage >&2                                     
        exit 1                                        
fi                                                    
                                                      
# set positional parameters                           
eval set -- "$opts"                                   
                                                      
while [[ : ]]; do                                     
        case "$1" in                                  
                -b | --build) BUILD=true; shift ;;    
                -r | --run) RUN=true; shift ;;        
                --) shift; break ;;                   
        esac                                          
done                                                  

echo "Remaining arguments: $@"
```