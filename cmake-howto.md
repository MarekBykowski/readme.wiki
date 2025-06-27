```
cmake -DCMAKE_BUILD_TYPE=Release -S /path/to/source-dir -B /path/to/build-dir
```

Then you can go to `/path/to/build-dir` and run `make` or run `make` from the top dir using `cmake`
```
cmake --build /path/to/build-dir
```