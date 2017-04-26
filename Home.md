Welcome to the Sistemas-Operativos wiki!
How to set up your raspberry pi with the right kernel and headers.In this case we are using the kernel version 4.4.50-v7+.
To upgrade or downgrade to this version use the _raspi-update _tool and the parameter obtained from https://github.com/Hexxeh/rpi-firmware/commits/master:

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

Make a node for the driver:
`sudo mknod /dev/gpio_driver c 240 0`

Allow for acctions on the driver node( **needs review**):
`sudo chmod 777 /dev/gpio_driver`

Remove the node:
`sudo rm /dev/gpio_driver`

Write from user space to the driver:
`echo 1 >> /dev/gpio_driver`

Verify kernel version:
`uname -r`

