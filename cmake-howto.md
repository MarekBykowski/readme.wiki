### Invoking cmake

```
cmake -DCMAKE_BUILD_TYPE=Release -S /path/to/source-dir -B /path/to/build-dir
```

Then you can either invoke directly `make` or run `make` from `cmake`  and run `make` or run `make` from the top dir using `cmake`
```
cd </path/to/build-dir>; make
```

or
```
cmake --build /path/to/build-dir
```

### Complete `hello world` example

main.cpp is
```
#include <stdio.h>
int main(int argc, char** argv){
	printf("Hello World\n");
	return 0;
}
```

CMakeLists.txt is 
```
project(HelloWorld)
cmake_minimum_required(VERSION 3.0)
add_executable(hello_world main.cpp)
```