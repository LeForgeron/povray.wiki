[Home](Home)
***
# Compilation

On Ubuntu 14.04, with 12 cores, and disabled io restrictions.

Remember to replace the value of COMPILED_BY with your data.

## With icpc compiler

* $ cd unix
* $ ./prebuild.sh
* $ cd ..
* $ ./configure COMPILED_BY="your name here \<with email address\>" --disable-io-restrictions LIBS="-lboost_system -lboost_thread" CXX=icpc CC=icc CPPFLAGS=-I/usr/include/x86_64-linux-gnu/c++/4.8 
* $ make -j 12
* $ make check


## With g++ compiler

* $ cd unix
* $ ./prebuild.sh
* $ cd ..
* $ ./configure COMPILED_BY="your name here \<with email address\>" --disable-io-restrictions LIBS="-lboost_system -lboost_thread" 
* $ make -j 12
* $ make check

## With clang compiler

* $ cd unix
* $ ./prebuild.sh
* $ cd ..
* $ ./configure COMPILED_BY="your name here \<with email address\>" --disable-io-restrictions LIBS="-lboost_system -lboost_thread" CXX=clang++ CC=clang 
* $ make -j 12
* $ make check



