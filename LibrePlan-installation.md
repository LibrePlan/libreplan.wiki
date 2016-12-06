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

WARNING: If you have memory problems review the section `Fix memory errors`

***
## Debian packages

There are Debian packages for Wheezy and Jessie (i386 and amd64), you can download them
from: http://sourceforge.net/projects/libreplan/files/LibrePlan/

Instructions:

* Download the package:

    `$ wget http://downloads.sourceforge.net/project/libreplan/LibrePlan/libreplan_1.4.1-1_amd64.deb`

* Install package:

    `# dpkg -i libreplan_1.4.1-1_amd64.deb`

* Install dependencies:

    `# apt-get install -f`

WARNING: If you have problems with printing support review the section `Fix
printing in Debian Squeeze`.

WARNING: If you have memory problems review the section `Fix memory errors`.
