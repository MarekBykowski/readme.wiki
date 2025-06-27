### Invoking cmake


Use `make` generator
```
cmake -G "UNix Makefiles" -DCMAKE_BUILD_TYPE=Release -S /path/to/source-dir -B /path/to/build-dir
```

or `Ninja` generator
```
cmake -G "Ninja" -DCMAKE_BUILD_TYPE=Release -S /path/to/source-dir -B /path/to/build-dir
```

Then you can either run `make` from the build dir or from the top dir using `cmake`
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