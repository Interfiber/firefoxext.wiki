# Installation

## Arch Linux install
firefoxext is available in the arch user repository. You can install it via you're aur helper, the below example uses [paru](https://github.com/Morganamilo/paru)
```bash
paru -S firefoxext
``` 

## From source
The from source install requires that you have the packages listed in [PACKAGES.md](https://github.com/Interfiber/firefoxext/blob/main/PACKAGES.md) installed on you're system. Then clone this repo with git and run the ```make``` command to build the source code. The binary will be built into ```./bin/firefoxext``` you can put this somewhere in you're path or run ```sudo make install``` to install it into ```/usr/bin/firefoxext```.