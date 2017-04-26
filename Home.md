Welcome to the Sistemas-Operativos wiki!
How to set up your raspberry pi with the right kernel and headers.In this case we are using the kernel version 4.4.50-v7+.
To upgrade or downgrade to this version use the raspi-update tool and the parameter obtained from https://github.com/Hexxeh/rpi-firmware/commits/master:

`sudo apt-get install raspi-update`

`sudo raspi-update 5224108`

## Useful Commands
Build a kernel module:
`make -C /lib/modules/$(uname -r)/build M=$(pwd) modules`

Clean the make directory:
`make -C /lib/modules/$(uname -r)/build M=$(pwd) clean`

Load the module:
`sudo insmod gpio_driver.ko`

Unload the module:
`sudo rmmod gpio_driver`