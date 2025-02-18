## Using the Image Build Script (image.sh)
This is the improved version of our incremental build script. It allows you to easily do full and incremental builds without having to push your work to your remote fork at github.com. It is advised that you utilize this script in your workflow for building quick docker images of the platform.  This implementation of our image builds also generates builds using a similar method as on github actions.  It will be a much smaller image (ex. ~ 2GB ) in comparison to images generated with incr.sh.

### Invoke the Script
```
# from the local HPCC-Platform repos base directory
./dockerfiles/image.sh build
```

This will generate a docker image in your docker environment.

Example: _hpccsystems/platform-core:9.10.x-debug-commit-hash_

To view images on your local machine, run `docker images`.


### Flags for modifying the incremental image scripts behavior

| Flag | Value | Description |
| ---------------- | ----------------- | ----------- |
|clean             |                   | remove all build artifacts |
|build             |                   | build the project |
|incr              |                   | perform an incremental build (faster version of 'build -m debug' |
|install           | \<file\|folder\>  | install from a local deb file or build folder |
|status            |                   | Tag the images as the latest |
|-m, --mode        | \<debug\|release\|relwithdebinfo\>| specify the build mode |
|-t, --tag         | \<tag\>           | tag the build volume with the current branch ref |
|-r, --reconfigure | \<Cmake Vars\>    | reconfigure CMake before building |



