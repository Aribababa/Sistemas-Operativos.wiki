Welcome to the Sistemas-Operativos wiki!
How to set up your raspberry pi with the right kernel and headers.In this case we are using the kernel version 4.4.50-v7+.
To upgrade or downgrade to this version use the raspi-update tool and the parameter obtained from https://github.com/Hexxeh/rpi-firmware/commits/master:

`sudo apt-get install raspi-update`

`sudo raspi-update 5224108`

## Useful Commands