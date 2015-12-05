# Installation

* To save time first install **machinekit** according to http://www.machinekit.io/docs/packages-debian/ . 
Xenomai and Posix flavours are sufficient.  

* Then install https://github.com/sittner/ec-debianize :
   ````
    $ git clone https://github.com/sittner/ec-debianize  
    $ cd ec-debianize   
    $ debian/configure -r
    $ dpkg-checkbuilddeps
    $ sudo apt-get -y install debhelper gettext autoconf automake libtool dpatch`
    $ dpkg-buildpackage
    $ cd ..
    $ sudo dpkg -i etherlabmaster*deb
    $ sudo /usr/sbin/update-ethercat-config
````