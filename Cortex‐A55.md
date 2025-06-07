```
For example, a processor described as implementing Armv8.2-A:

Must implement all the mandatory features of Armv8.0-A, Armv8.1-A and Armv8.2-A
Is permitted to implement some features from Armv8.3-A
Is not permitted to implement features from Armv8.4-A and later extensions
```

https://www.vlsiguru.com/arm-architecture-training/

The PC can be read using:  
ADR Xd, .

https://arm.fuseuniversal.com/

https://thinkingeek.com/categories/aarch64/

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

```mermaid
graph TD;
    A[web-app-1] -- uses -- B[web-network]
    C[db-app-1] -- uses -- B
    D[docker-host] -- manages -- B
    E[web-app-2] -- uses -- B
    F[docker-image] -- creates -- A
```