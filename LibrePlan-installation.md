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

***

## Fedora, CentOS and openSUSE OBS (openSUSE Build Service)

Instructions depending on the distribution:

* Fedora 23:

    `# cd /etc/yum.repos.d`                
    `# wget download.opensuse.org/repositories/home:/jsuarezr:/LibrePlan/Fedora_23/home:jsuarezr:LibrePlan.repo`               
    `# yum install libreplan`         
 
  Follow the instructions in /usr/share/doc/libreplan-1.4.1/README.Fedora afterwards.

* Fedora 22:

    `# cd /etc/yum.repos.d`      
    `# wget download.opensuse.org/repositories/home:/jsuarezr:/LibrePlan/Fedora_22/home:jsuarezr:LibrePlan.repo`      
    `# yum install libreplan`                        

  Follow the instructions in /usr/share/doc/libreplan-1.4.1/README.Fedora afterwards.

* CentOS 7:

    `# cd /etc/yum.repos.d`                      
    `# wget download.opensuse.org/repositories/home:/jsuarezr:/LibrePlan/CentOS_7/home:jsuarezr:LibrePlan.repo`                                 
    `# yum install libreplan`                               

* CentOS 6:

    `# cd /etc/yum.repos.d`               
    `# wget download.opensuse.org/repositories/home:/jsuarezr:/LibrePlan/CentOS_CentOS-6/home:jsuarezr:LibrePlan.repo`                        
    `# yum install libreplan`                    

* openSUSE Leap_42.1:

    `# cd /etc/zypp/repos.d`                                   
    `# wget download.opensuse.org/repositories/home:/jsuarezr:/LibrePlan/openSUSE_Leap_42.1/home:jsuarezr:LibrePlan.repo`                      
    `# zypper ref`                        
    `# zypper install libreplan`                       

* openSUSE Factory:

    `# cd /etc/zypp/repos.d`                
    `# wget download.opensuse.org/repositories/home:/jsuarezr:/LibrePlan/openSUSE_Factory/home:jsuarezr:LibrePlan.repo`                         
    `# zypper ref`                            
    `# zypper install libreplan`                          

* openSUSE 13.2:

    `# cd /etc/zypp/repos.d`                          
    `# wget download.opensuse.org/repositories/home:/jsuarezr:/LibrePlan/openSUSE_13.2/home:jsuarezr:LibrePlan.repo`                          
    `# zypper ref`                  
    `# zypper install libreplan`                  

* openSUSE 13.1:

    `# cd /etc/zypp/repos.d`            
    `# wget download.opensuse.org/repositories/home:/jsuarezr:/LibrePlan/openSUSE_13.1/home:jsuarezr:LibrePlan.repo`                         
    `# zypper ref`                
    `# zypper install libreplan`                        

WARNING: If you have memory problems review the section `Fix memory errors`.
