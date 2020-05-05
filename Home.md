## Welcome to the ROOTInstallation !

This is a step by step tutorial that show how to open the root - CERN in a CentOS 7 ( my CentOS 7 PC is totally new). So this is all you need to do to get the ROOT - no advanced features - in your machine.

If you want only the commands to put in your terminal, you can go to the code in this repertory. 

This was created and tested in April 2020.

In a Ubuntu do not forget of building essentials with : 

$ sudo apt-get install build-essential

### Fastest way : install with binaries

We first download the required and (some) recommended packages for the root with(remembering to confirm the installation with y): 

$ sudo yum install git cmake gcc-c++ gcc binutils libX11-devel libXpm-devel libXft-devel libXext-devel

(these are only strongly recommended and some of them might no be available when you try to install) 

$ sudo yum install gcc-gfortran openssl-devel pcre-devel mesa-libGL-devel mesa-libGLU-devel glew-devel ftgl-devel mysql-devel fftw-devel cfitsio-devel graphviz-devel avahi-compat-libdns_sd-devel libldap-dev python-devel libxml2-devel gsl-static

To be sure that we are in the same place in the terminal : 

$ cd --

Then we download the binaries from the official website : 

$ wget https://root.cern/download/root_v6.18.04.Linux-centos7-x86_64-gcc4.8.tar.gz

We decompress and the root is downloaded : 

$ tar xfzv root_v6.18.04.Linux-centos7-x86_64-gcc4.8.tar.gz

Finally, just use this command to make it possible to open the root only with the simple command $ root at the terminal : 

$ source /home/[insert-here-your-username]/root/bin/thisroot.sh

And now, you have everything done. Start using root with the command : 

$ root 

And you can close the root with : 

$ .q

In the terminal where root is open (what usually says : root[i] ; so type : root[i] .q ).

That's all folks !! I hope it works for you.

### If you want to build from source :


First we will download the root source(we are getting the Old root Release 6.20/04 - 2020-04-01) from [https://root.cern.ch/content/release-62004](https://root.cern.ch/content/release-62004) at /home/user .

Or with your terminal. Open your terminal and make sure you are at /home/user (to be sure $ cd -- ) : 

$ wget https://root.cern/download/root_v6.20.04.source.tar.gz

This may take a few minutes.

Meanwhile, we can download the required and (some) recommended packages for the root with(remembering to confirm the installation with y): 

$ sudo yum install git cmake gcc-c++ gcc binutils libX11-devel libXpm-devel libXft-devel libXext-devel

(these are only strongly recommended and some of them might no be available when you try to install) 

$ sudo yum install gcc-gfortran openssl-devel pcre-devel mesa-libGL-devel mesa-libGLU-devel glew-devel ftgl-devel mysql-devel fftw-devel cfitsio-devel graphviz-devel avahi-compat-libdns_sd-devel libldap-dev python-devel libxml2-devel gsl-static

Ando also we can create the directory where we are going to keep the root with : 

$ mkdir root6

### Building

Now, we will move the source to the new directory and acess the directory : 

$ mv root_v6.20.04.source.tar.gz root6 

$ cd root6

Here, we will extract the tar.gz : 

$ tar xfzv root_v6.20.04.source.tar.gz

Now, we create the building directory (It is not supported to build ROOT on the source directory) and go to this directory:

$ mkdir root-6.20.04-build

$ cd root-6.20.04-build

Here, we can start building the root with the cmake (you need a cmake version 3.9 or higher, if you do not know your version, check it with $ cmake --version - how to update after the next command) build-generator tool (we will need to insert the path to the source) : 

$ cmake /home/[insert-here-your-user-name]/root6/root-6.20.04

### Updating cmake version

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

Go back to the build directory ($ cd --  $ cd /home/[insert-here-your-user-name]/root6/root-6.20.04-build) and try cmake again.)

### Back to building

Some tests may fail, but do not worry about them.

Now, continue with the cmake : 
(where N is the number of available cores)

$ cmake --build . -- -jN 

This may take one hour or more.

(If you had an error at this point, delete everything in the file -build, delete the file extracted and extract again, but now make sure once again you have all the packages, trying to downloading them again, and the cmake update. Make the cmake again and build again. This should work now.)

Finally, just to make it possible to open the root only with the simple command $ root at the terminal, edit the bashrc with : 

$ gedit ~/.bashrc

Then add this line of code to a new last line of the bash document : 

$ source /home/[insert-here-your-username]/root6/root-6.20.04-build/bin/thisroot.sh

Save the document and close the terminal.

Or do it for each terminal you open : 

$ source /home/[insert-here-your-username]/root6/root-6.20.04-build/bin/thisroot.sh

And now, you have everything done. Start using root with the command : 

$ root 

And you can close the root with : 

$ .q

In the terminal where root is open (what usually says : root[i] ; so type : root[i] .q ).

That's all folks !! I hope it works for you.



### My sources :  

https://root.cern.ch/building-root#basic

https://root.cern.ch/build-prerequisites

https://www.youtube.com/watch?v=3cVrIjsZ_sk

And this is the way I installed, so I tested that it works. 

Remember it can get outdated. April 2020 (last test).


Keywords : Download root cern for Centos 7. install root cern for Centos 7. dowloading root cern for Centos 7. build root cern for Centos 7 . building root cern for Centos 7. root in for Centos 7. Full download root explanation.



