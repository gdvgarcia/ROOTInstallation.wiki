Welcome to the ROOTInstallation !

First we will download the root source(we are getting the Old root Release 6.20/04 - 2020-04-01) at [https://root.cern.ch/content/release-62004](https://root.cern.ch/content/release-62004) .

Or with : 

$ wget https://root.cern/download/root_v6.20.04.source.tar.gz

This may take a few minutes.

Meanwhile, we can create the directory where we are going to keep the root with : 

$ mkdir root6

Now, we will move the source to the new directory and acess the directory : 

$ mv root_v6.20.04.source.tar.gz root6 

$ cd root6

Here, we will extract the tar.gz : 

$ tar xfzv root_v6.20.04.source.tar.gz

We can download the required and (some) recommended (more recommended can be found in the sources at the end) packages for the root with(remembering to confirm the installation with y): 

$ sudo yum install git cmake gcc-c++ gcc binutils libX11-devel libXpm-devel libXft-devel libXext-devel

(these are only recommended and some of them might no be available when you try to install) 
$ sudo yum install openssl-devel pcre-devel mesa-libGL-devel mesa-libGLU-devel glew-devel ftgl-devel mysql-devel fftw-devel cfitsio-devel graphviz-devel avahi-compat-libdns_sd-devel libldap-dev libxml2-devel gsl-static


Now, we create the building directory (It is not supported to build ROOT on the source directory) and go to this directory:

$ mkdir root_v6.20.04-build

$ cd root_v6.20.04-build

Here, we can start building the root with the cmake (you need a cmake version 3.9 or higher, if you do not know your version, try it and it will tell you if you need to update - how to update after the next command) build-generator tool (we will need to insert the path to the source) : 

$ cmake /home/[insert-here-your-user-name]/root6/root-6.20.04

(If you have to update your cmake follow this instructions (here we will update to cmake 3.15.0) : 

$ cd --

$ wget https://cmake.org/files/v3.15/cmake-3.15.0.tar.gz

$ tar -zxvf cmake-3.15.0.tar.gz

$ cd cmake-3.15.0

$ sudo ./bootstrap --prefix=/usr/local

This may take a while.

$ sudo make

$ sudo make install

$ vi ~/.bash_profile PATH=/usr/local/bin:$PATH:$HOME/bin

Close your terminal. Open it again and check the version :

$ cmake --version

Go back to the build directory ($ cd --  $ /home/[insert-here-your-user-name]/root6/root_v6.20.04-build).)


My sources :  

https://root.cern.ch/building-root#basic

https://root.cern.ch/build-prerequisites

https://www.youtube.com/watch?v=3cVrIjsZ_sk

And this is the way I installed, so I tested that it works. 

Remember it can get outdated. April 2020 (last test).





This will download the root_v6.20.04.source.tar.gz at /home .

From a CentOS 7 recently download, all you need to do to get the ROOT - no advanced feautures - in your machine.
https://root.cern.ch/building-root#basic
https://root.cern.ch/building-root
https://www.youtube.com/watch?v=3cVrIjsZ_sk
