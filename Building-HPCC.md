Assuming you already have your git repository set up (see [[Git-step-by-step]]), you can build and install HPCC.

## Prerequisites

The build process requires some additional packages:
NodeJS (this is used to package the ECL Watch and related web pages):

[https://nodejs.org/en/download/package-manager/](https://nodejs.org/en/download/package-manager/)

On Linux (Ubuntu 12.04):

    sudo apt-get install g++ gcc make cmake bison flex binutils-dev libldap2-dev libcppunit-dev libicu-dev libxslt1-dev zlib1g-dev libboost-regex-dev libssl-dev libarchive-dev python2.7-dev libv8-dev openjdk-7-jdk libapr1-dev libaprutil1-dev libhiredis-dev libtbb-dev libnuma-dev libevent-dev

On Linux (Ubuntu 13.10):

    sudo apt-get install g++ gcc make cmake bison flex binutils-dev libldap2-dev libcppunit-dev libicu-dev libxslt1-dev zlib1g-dev libboost-regex-dev libssl-dev libarchive-dev python2.7-dev libv8-dev openjdk-7-jdk libapr1-dev libaprutil1-dev libhiredis-dev libnuma-dev libevent-dev

On Linux (Ubuntu 14.04):

    sudo apt-get install g++ gcc make cmake bison flex binutils-dev libldap2-dev libcppunit-dev libicu-dev libxslt1-dev zlib1g-dev libboost-regex-dev libssl-dev libarchive-dev python2.7-dev libv8-dev openjdk-7-jdk libapr1-dev libaprutil1-dev libiberty-dev libhiredis-dev libtbb-dev libxalan-c-dev libnuma-dev libevent-dev

On Linux (Ubuntu 16.04):

    sudo apt-get install cmake bison flex build-essential binutils-dev libldap2-dev libcppunit-dev libicu-dev libxslt1-dev zlib1g-dev libboost-regex-dev libssl-dev libarchive-dev python-dev libv8-dev default-jdk libapr1-dev libaprutil1-dev libiberty-dev libhiredis-dev libtbb-dev libxalan-c-dev libnuma-dev nodejs-legacy libevent-dev

On Linux (Centos 6.4):

    sudo yum install gcc-c++ gcc make bison flex binutils-devel openldap-devel libicu-devel libxslt-devel libarchive-devel boost-devel openssl-devel apr-devel apr-util-devel hiredis-devel numactl-devel libmysqlclient-dev libevent-devel tbb-devel

The version of cmake that is in the Centos 6.4 repositories is too old, so you will need to download the source from www.cmake.org and build and install from source - this is quite straightforward.

On Linux (Fedora 19):

    sudo yum install gcc-c++ gcc make fedora-packager cmake bison flex binutils-devel openldap-devel libicu-devel  xerces-c-devel xalan-c-devel libarchive-devel boost-devel openssl-devel apr-devel apr-util-devel

On Linux (Fedora 23):

    sudo dnf install gcc-c++ gcc make fedora-packager cmake bison flex binutils-devel openldap-devel libicu-devel  xerces-c-devel xalan-c-devel libarchive-devel boost-devel openssl-devel apr-devel apr-util-devel numactl-devel tbb-devel libxslt-devel nodejs

On Mac (Snow Leopard):

    sudo port install bison flex binutils openldap icu xalanc zlib boost openssl libarchive

You can disable some functionality in order to reduce the list of required components, if necessary. Optional components, such as the plugins for interfacing to external languages, will be disabled automatically if the required libraries and headers are not found at build time.

Optional dependencies:

To build with support for all the plugins for third party embedded code, additional dependencies may be required. If not found, the system will default to skipping those components.

Building with R Support:

  To install the prerequisites for building R support, use the following for all distros (except Ubuntu 14.04):

    sudo apt-get install r-base r-cran-rcpp
    wget http://cran.r-project.org/src/contrib/Archive/RInside/RInside_0.2.10.tar.gz
    sudo R CMD INSTALL RInside_0.2.10.tar.gz

  To install the prerequisites for building R support on  Ubuntu 14.04:

    sudo apt-get install r-base r-cran-rcpp
    wget http://cran.r-project.org/src/contrib/RInside_0.2.12.tar.gz
    sudo R CMD INSTALL RInside_0.2.12.tar.gz


## Get Latest Sources

(See [[Git-step-by-step]] for full instructions)

```
git fetch upstream
git checkout master
git pull
git submodule update --init --recursive
```

Alternatively, for a quick build, you can simply do..

```
git clone [-b <branch name>] --recurse-submodules https://github.com/hpcc-systems/HPCC-Platform.git
```
Where [ ] denotes an optional argument.


## CMake

When building with CMake, it is recommended to create a separate directory for the built files. You can create it either inside the source tree or outside, depends much on personal preference. I'll assume you're creating it outside. If your source is under, say, `~/hpcc/src`, create a build directory outside of the tree at `~/hpcc/build`.

Now you need to run CMake to populate your build directory with Makefiles and special configuration to build HPCC, packages, tests, etc.

For release builds, do:

    cd ~/hpcc/build
    cmake ../src

 
For Plugins, do:

    Make sure the build directory is cleared, target the normal platform
    # cmake –D<Plugin Name>=ON ../HPCC-Platform
    # make –j6 package
    *these are the allowable names for plugin names;
    CASSANDRAEMBED
    REMBED
    V8EMBED
    MEMCACHED
    PYEMBED
    REDIS
    JAVAEMBED
    KAFKA
    SQLITE3EMBED
    MYSQLEMBED

If testing during development and you want to include plugins (except R) in the package, do:
    cd ~/hpcc/build
    cmake -DTEST_PLUGINS=ON ../src
  
If you're running a debug build, do:

    cd ~/hpcc/build
    cmake -DCMAKE_BUILD_TYPE:STRING=Debug ../src

To build the client tools only, do:

    cd ~/hpcc/build
    cmake -DCLIENTTOOLS_ONLY=1 ../src

In some cases, users have found that when packaging for ubuntu, the dpkg-shlibdeps portion of the packaging adds an exceptional amount of time to the build process.  To turn this off (and to create a package without dynamic dependency generation) do:

    cd ~/hpcc/build
    cmake -DUSE_SHLIBDEPS=OFF ../src

CMake will check for necessary dependencies like binutils, boost regex, cppunit, pthreads, etc. If everything is correct, it'll create the necessary Makefiles and you're ready to build HPCC.

####NOTE:
We default to using libxslt in place of Xalan for xslt support. Should you prefer to use libxalan, you can specify -DUSE_LIBXALAN on the cmake command line.

## Building

It doesn't take too long to compile HPCC, but it's highly recommended that you use all your CPUs to do so. When building complex projects (where I/O plays an important part), it's often recommended to use 50% more threads than the number of CPUs you have.

So, on a quad-core machine, the command you should type is:

    make -j6

Alternatively you can call a build system agnostic variant (works with make, ninja, XCode, Visual Studio etc.)

    cmake --build .

That will make all binaries, libraries and scripts necessary to create the package.

## Creating a package

The recommended way to install HPCC in your machine (even for testing) is to use distro packages. CMake has already detected your system, so it know whether to generate TGZ files, DEP or RPM packages.

Just type:

    make package

Alternatively you can use the build system agnostic variant:

    cmake --build . --target package

and it'll create the appropriate package for you to install. The package will be inside the build directory.

In my system (Ubuntu 11.04), it created a package called `hpccsystems-platform-community_3.3.0-1trunk-Debugnatty_amd64.deb`.

## Installing the package

The HPCC package has dependencies built in, and your system might not have them all (you can have the source package in order to build, but not the library package installed by your package manager, for example).

Install the package:

    sudo dpkg -i hpccsystems-platform-community_6.0.0-trunk0trusty_amd64.deb

(note that the name of the package you just built will depend on the branch you checked out, the distro, and other options).

Now fix any missing dependencies:

    sudo apt-get -f install

(see [here](https://help.ubuntu.com/community/InstallingSoftware) for Ubuntu based installation).

## Starting the services

If your installation succeeded, you should see the service in `/etc/init.d` (or `/etc/rc.d/init.d` on RPM based distros) called `hpcc-init`. This service follows the standard Linux service interface, where you can use commands like:

    sudo /etc/init.d/hpcc-init status
    sudo /etc/init.d/hpcc-init start
    sudo /etc/init.d/hpcc-init stop

Use `hpcc-init start` and make sure there are no error messages. If everything went ok, check that the cluster is up and running by visiting the [admin page](http://localhost:8010/) on your browser.

# To create a development installation on Linux

1. Check out sources (for example, to directory ~/hpcc)
2. Create a build directory alongside your source
3. export a DESTDIR which will act as the new root of your installation. _This must be done before you attempt to build makefiles for the project_
4. To create makefiles and have the ability to run the applications as non-superuser, execute

       cmake -DRUNTIME_USER=$USER ~/hpcc
5. To build the makefiles just created above, run

       make
6. To install the project under DESTDIR, run

       make install
7. To populate environment xml's and conf files necessary for running your development installation, run

       make configure
8. To start up the platform, execute all binaries and scripts under DESTDIR as a regular user, example

       $DESTDIR/etc/init.d/hpcc-init start
9. All runtime files will be under $DESTDIR/var/{log,lib,run,lock}
10. To patch your running installation, simply modify the source, and then from the build directory.  Which will recompile any changes and only install files into the platform that have been modified.  Run

       make install
    
11. Restart the platform (or specific component that had modifications), example   

       $DESTDIR/etc/init.d/hpcc-init restart

## TODO

- How to cross compile to other architectures
- More Windows details