## Using the Image Build Script (image.sh)
This is the improved version of our incremental build script. It allows you to easily do full and incremental builds without having to push your work to your remote fork at github.com. It is advised that you utilize this script in your workflow for building quick docker images of the platform.  This implementation of our image builds also generates builds using a similar method as on github actions.  It will be a much smaller image (ex. ~ 2GB ) in comparison to images generated with incr.sh.

### Invoke the Script
```
# from the local HPCC-Platform repos base directory
./dockerfiles/image.sh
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
|-m, --mode        | \<debug\|release\>| specify the build mode |
|-t, --tag         | \<tag\>           | tag the build volume with the current branch ref |
|-r, --reconfigure | \<Cmake Vars\>    | reconfigure CMake before building |


## Using the Incremental Build Script (incr.sh)
This script is an older way to build the Platform image. 

The following steps are an outline of how to utilize the incremental image build script located in HPCC-Platform/dockerfiles/incr.sh.  It is important to understand that this script pulls from the supplied users HPCC-Platform git repository, not the local repository sitting on disk.  So to ensure that all of a users changes are contained in the final image, it is imperative that the work is pushed to the users github.com/user_name/HPCC-Platform fork.

The build will attempt to use a public image as a base to increase the speed of the overall build, so only select libraries have to be regenerated.

### Invoke the script
Make your locally made changes available by issuing a commit, and pushing to your github.com fork of HPCC-Platform.  While still on the branch that you pushed, we will then invoke the incremental build script with the -u flag.

```
# from the local HPCC-Platform repos base directory
./dockerfiles/incr.sh -u <github_user_name>
```

This will generate a docker image in your docker environment. At the end of the script it will display an image name.

Example: _docker.io/hpccsystems/platform-build:9.10.4-rc1-Debug_

To view images on your local machine, run `docker images`.  You should see an image with the same Repository and Tag that you saw at the end of your successful build.


### Flags for modifying the incremental image scripts behavior


| Flag | Value | Description |
| ---- | ----- | ----------- |
|-d | \<docker-repo\> | Specify the repo to publish images to |
|-f |                 | Force build from scratch |
|-b |                 | Build type (e.g. Debug / Release) |
|-h |                 | Display help |
|-l |                 | Tag the images as the latest |
|-n |                 | Tag the image with a custom name (e.g. -n HPCC-25285) |
|-p |                 | Push images to docker repo |
|-r |                 | Override git upstream repo name (default is 'upstream') |
|-t | \<num-threads\> | Override the number of build threads |
|-u | \<user\>        | Specify the build user |
|-a | \<pat\>         | Personal access token for github packages |
|-v |                 | use verbose buildkit mode |

