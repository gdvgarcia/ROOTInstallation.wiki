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

We can download the required and recommended packages for the root with : 

$ sudo yum install git cmake gcc-c++ gcc binutils libX11-devel libXpm-devel libXft-devel libXext-devel





This will download the root_v6.20.04.source.tar.gz at /home .

From a CentOS 7 recently download, all you need to do to get the ROOT - no advanced feautures - in your machine.
https://root.cern.ch/building-root#basic
https://root.cern.ch/building-root
https://www.youtube.com/watch?v=3cVrIjsZ_sk
