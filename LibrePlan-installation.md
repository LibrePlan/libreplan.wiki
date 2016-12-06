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


***
Microsoft Windows

In development...

***

RPM Packages

There are several LibrePlan RPM packages available in the following URL:
http://download.opensuse.org/repositories/home:/jsuarezr:/LibrePlan/

Follow the instructions in the corresponding README file to finish the installation.

WARNING: If you have memory problems review the section `Fix memory errors`.

***

# LibrePlan manual installation

***

Debian/Ubuntu

* Install requirements:

    `# apt-get install openjdk-7-jre postgresql postgresql-client tomcat7 libpg-java cutycapt xvfb`

* Connect to database:

    `# su postgres -c psql`

* Use SQL sentences to create database:

    `CREATE DATABASE libreplan;`               
    `CREATE USER libreplan WITH PASSWORD 'libreplan';`                    
    `GRANT ALL PRIVILEGES ON DATABASE libreplan TO libreplan;`                    

* Download database installation script:

    `$ wget -O install.sql http://downloads.sourceforge.net/project/libreplan/LibrePlan/install_1.4.0.sql`

WARNING: The 1.4.1.sql file is specific for a MySQL install.

* Create database structure:

    `$ psql -h localhost -U libreplan -W libreplan < install.sql`

WARNING: It is very important to execute the previous command specifiying
``libreplan`` user (as you can see in the ``-U`` option). Otherwise your
LibrePlan installation is not going to start properly and you could find in
your log files something like that: `JDBCExceptionReporter  - ERROR: permission denied for relation entity_sequence`

* Download ``.war`` file from SourceForge.net:

    `$ wget -O libreplan.war http://downloads.sourceforge.net/project/libreplan/LibrePlan/libreplan_1.4.1.war`

* Create a new file ``/etc/tomcat7/Catalina/localhost/libreplan.xml`` (file
  name has to match with ``.war`` name) with database configuration for
  Tomcat 7:

    `<?xml version="1.0" encoding="UTF-8"?>`           
    `<Context antiJARLocking="true" path="">`                  
        `<Resource name="jdbc/libreplan-ds" auth="Container"`                      
            `type="javax.sql.DataSource"`                        
            `maxActive="100" maxIdle="30" maxWait="10000"`                  
            `username="libreplan" password="libreplan"`                  
            `driverClassName="org.postgresql.Driver"`                         
            `url="jdbc:postgresql://localhost/libreplan" />`                      
    `</Context>`                   

* Add next lines to Tomcat 7 policy file ``/etc/tomcat7/catalina.policy`` or ``/var/lib/tomcat7/conf``  or ``/etc/tomcat7/policy.d/03catalina.policy``
  with the following content:

    `grant codeBase "file:/var/lib/tomcat7/webapps/libreplan/-" {`                
       `permission java.security.AllPermission;`                          
    `};`                              
    `grant codeBase "file:/var/lib/tomcat7/webapps/libreplan.war" {`                   
       `permission java.security.AllPermission;`                  
    `};`                       

NOTE: For Tomcat 6, create a ``/etc/tomcat6/policy.d/51libreplan.policy`` and replace `̀ tomcat7`` by ``tomcat6``.

* Also add next lines to Tomcat 7 policy file::

    `grant codeBase "file:${catalina.home}/bin/tomcat-juli.jar" {`                
      `...`                 
      `// begin:libreplan`                     
      `permission java.io.FilePermission                                         "${catalina.base}${file.separator}webapps${file.separator}libreplan${file.separator}WEB-                 INF${file.separator}classes${file.separator}logging.properties", "read";`                   
      `// end:libreplan`                      
      `...`                   
    `};`                   

NOTE: For Tomcat 6, this is the ``/etc/tomcat6/policy.d/03catalina.policy``.

* Add link to Java JDBC driver for PostgreSQL in Tomcat6 libraries directory:

    `# ln -s /usr/share/java/postgresql-jdbc4.jar /usr/share/tomcat7/lib/`

* Copy war to Tomcat 7 web applications directory:

    `# cp libreplan.war /var/lib/tomcat7/webapps/`

* Restart Tomcat 7:

    `# /etc/init.d/tomcat7 restart`

* Go to http://localhost:8080/libreplan/

WARNING: If you have problems with printing support review the last section `Fix
printing in Debian Squeeze`.

***

## openSUSE

* Install requirements:

    `# zypper install java-1_7_0-openjdk postgresql-server postgresql tomcat7 xorg-x11-server`

* JDBC Driver manual installation:

    `# cd /usr/share/java/`              
    `# wget http://jdbc.postgresql.org/download/postgresql-9.2-1004.jdbc41.jar`                  
    `# mv postgresql-9.2-1004.jdbc41.jar postgresql-jdbc4.jar`             

* Follow instructions [here](https://github.com/LibrePlan/libreplan/wiki/LibrePlan-compilation#cutycapt-compilation) to compile and install CutyCapt

* Start database service:

    `# /etc/init.d/postgresql start`

* Connect to database:

    `# su postgres -c psql`

* SQL sentences to create database:

    `CREATE DATABASE libreplan;`          
    `CREATE USER libreplan WITH PASSWORD 'libreplan';`                    
    `GRANT ALL PRIVILEGES ON DATABASE libreplan TO libreplan;`                     

* Set ``postgres`` user password:

    `ALTER USER postgres WITH PASSWORD 'postgres';`                    

* Edit ``/var/lib/pgsql/data/pg_hba.conf`` and replace ``ident`` by ``md5``

* Restart database service:

    `# /etc/init.d/postgresql restart`

* Download database installation script:

    `$ wget -O install.sql http://downloads.sourceforge.net/project/libreplan/LibrePlan/install_1.4.0.sql`

* Create database structure:

    `$ psql -h localhost -U libreplan -W libreplan < install.sql`

WARNING:It is very important to execute the previous command specifiying
``libreplan`` user (as you can see in the ``-U`` option). Otherwise your
LibrePlan installation is not going to start properly and you could find in
your log files something like that: `JDBCExceptionReporter  - ERROR: permission denied for relation entity_sequence`

* Download ``.war`` file from SourceForge.net:

    `$ wget -O libreplan.war http://downloads.sourceforge.net/project/libreplan/LibrePlan/libreplan_1.4.1.war`

* Create a new file ``/etc/tomcat7/Catalina/localhost/libreplan.xml`` (file
  name has to match with ``.war`` name) with database configuration for
  Tomcat 7:

    `<?xml version="1.0" encoding="UTF-8"?>`          
    `<Context antiJARLocking="true" path="">`                    
        `<Resource name="jdbc/libreplan-ds" auth="Container"`                        
            `type="javax.sql.DataSource"`                  
            `maxActive="100" maxIdle="30" maxWait="10000"`                   
            `username="libreplan" password="libreplan"`                  
            `driverClassName="org.postgresql.Driver"`                     
            `url="jdbc:postgresql://localhost/libreplan" />`                        
    `</Context>`                        

* Add link to Java JDBC driver for PostgreSQL in Tomcat7 libraries directory:

    `# ln -s /usr/share/java/postgresql-jdbc4.jar /usr/share/tomcat7/lib/`

* Copy war to Tomcat 7 web applications directory:

    `# cp libreplan.war /srv/tomcat7/webapps/`

* Restart Tomcat 7:

    `# /etc/init.d/tomcat7 restart`

* Go to http://localhost:8080/libreplan/

***

## Microsoft Windows

* Download and install latest Java Runtime Environment 7uXX (JRE7uXX): [link](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html)

* Download and install latest PostgreSQL database: [link](http://www.enterprisedb.com/products-services-training/pgdownload#windows)

* Download and install Apache Tomcat 6: [link](http://tomcat.apache.org/download-60.cgi)

NOTE: In JDK folder there is JRE folder

* Set up JDBC41 PostgreSQL Driver:

    * Download latest driver [here](https://jdbc.postgresql.org/download.html)
    * Copy downloaded `*.jar` file to JRE location: (e.g. `C:\Program Files\Java\jre7\lib\ext`)

* Download latest ``.war`` file from SourceForge.net (for PostgreSQL) and rename it to libreplan.war:

    * The link is [here](http://sourceforge.net/projects/libreplan/files/LibrePlan/)

* Create database:

    `CREATE DATABASE libreplan;`

* Use SQL sentences:

    `CREATE USER libreplan WITH PASSWORD 'libreplan';`            
    `GRANT ALL PRIVILEGES ON DATABASE libreplan TO libreplan;`                   
    `REVOKE ALL`                  
    `ON ALL TABLES IN SCHEMA public`                  
    `FROM PUBLIC;`                    
    `GRANT SELECT, INSERT, UPDATE, DELETE`                 
    `ON ALL TABLES IN SCHEMA public`                    
    `TO libreplan;`                       

* Restore PostgreSQL / MySQL dump:

* Create an Environment Variable JRE_HOME: You need to set it to your JRE installed directory

* Configure Apache Tomcat Server

* Put libreplan.war file to Apache Tomcat webapps folder (e.g. `C:/Program Files/Apache Software Foundation/Tomcat 6.0/webapps/`)

* Go to localhost folder (e.g. `C:/Program Files/Apache Software Foundation/Tomcat 6.0/conf/Catalina/localhost/`)
  and create there libreplan.xml file with this lines of code:

    `<?xml version="1.0" encoding="UTF-8"?>`               
    `<Context antiJARLocking="true" path="">`                      
        `<Resource name="jdbc/libreplan-ds" auth="Container"`                   
            `type="javax.sql.DataSource"`                       
            `maxActive="100" maxIdle="30" maxWait="10000"`                  
            `username="libreplan" password="libreplan"`                   
            `driverClassName="org.postgresql.Driver"`                  
            `url="jdbc:postgresql://localhost/libreplan" />`                         
    `</Context>`                            

* Start Apache Tomcat server: Example location: `C:/Program Files/Apache Software Foundation/Tomcat 6.0/bin/Tomcat6.exe`

If you will face `SKIP_IDENTIFIER_CHECK` error, refer to this 
 [link.]( http://stackoverflow.com/questions/24546304/how-to-skip-java-reserve-keyword-identifier-check-in-tomcat)

* Go to http://localhost:8080/libreplan