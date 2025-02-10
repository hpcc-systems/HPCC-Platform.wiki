## What is an incremental build

The following steps are an outline of how to utilize the incremental image build script located in HPCC-Platform/dockerfiles/incr.sh.  It is important to understand that this script pulls from the supplied users HPCC-Platform git repository, not the local repository sitting on disk.  So to ensure that all of a users changes are contained in the final image, it is imperative that the work is pushed to the users github.com/user_name/HPCC-Platform fork.

The build will attempt to use a public image as a base to increase the speed of the overall build, so only select libraries have to be regenerated.

### Invoke the script
Make your locally made changes available by issuing a commit, and pushing to your github.com fork of HPCC-Platform.  While still on the branch that you pushed, we will then invoke the incremental build script with the -u flag.

```
# from the local HPCC-Platform repos base directory
./dockerfiles/.incr.sh -u <github_user_name>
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

