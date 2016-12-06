# LibrePlan automatic installation
***
## Docker image

The easiest way to have a working LibrePlan instance in no time is to use LibrePlan docker images.
Beside the classic Libreplan/Postgresql image, you'll also find a MySQL/MariaDB one.

See https://hub.docker.com/r/libreplan/libreplan/ for detailed information and instruction.

***
## Ubuntu PPAs

There are Ubuntu PPAs for different versions (Precise, Trusty, Utopic and Vivid), you
can find more info in the following URL: https://launchpad.net/~libreplan/+archive/ppa

Instructions:

    `$ sudo add-apt-repository ppa:libreplan/ppa`               
    `$ sudo apt-get update`                         
    `$ sudo apt-get install libreplan`      
                 
TIP: If you do not have `add-apt-repository` command, you will need to install
  `software-properties-common` package before running the previous commands.
  You can do it with the following line: `sudo apt-get install software-properties-common`

WARNING: If you have memory problems review the section "Fix memory errors"


