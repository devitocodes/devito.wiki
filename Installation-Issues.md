# Linux
### Building pyrevolve without Python.h
```bash
...
  pyrevolve/crevolve.cpp:27:10: fatal error: Python.h: No such file or directory
     27 | #include "Python.h"
        |          ^~~~~~~~~~
  compilation terminated.
  error: command 'x86_64-linux-gnu-gcc' failed with exit status 1
...
```
Solution
```bash
(sudo) apt-get install python3-dev 
```


# OSX
Most OSX issues we've seen stem from compiler issues. Please make sure you have a functioning C/C++ compiler before trying to install/use Devito. 

# Windows
We test devito on Linux and MacOS, but not on Windows. However, we know that several users have successfully adopted one of the following approaches:

## Windows Subsystem for Linux
* Enable the windows subsystem for Linux following the instructions [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
* Get a working bash shell on ubuntu (through WSL)
* Install [conda](https://conda.io/docs/user-guide/install/linux.html) and [gcc](https://askubuntu.com/a/154406)
* Proceed with the devito conda-based install instructions

## Docker
* Install Docker using the instructions [here](https://docs.docker.com/v17.09/docker-for-windows/install/)
* Ensure that `git config --global core.autocrlf false` is set to prevent modification of line endings when cloning the repository
* Proceed with the devito docker-based install instructions

## Virtual Machine
* Follow the instructions [here](https://www.lifewire.com/install-ubuntu-linux-windows-10-steps-2202108) to install Ubuntu inside a virtual machine on windows. 
* Install [conda](https://conda.io/docs/user-guide/install/linux.html) and [gcc](https://askubuntu.com/a/154406)
* Proceed with the devito conda-based install instructions
