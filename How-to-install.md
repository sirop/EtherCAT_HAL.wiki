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
* I compiled the EtherCAT components within the machinekit source directory,
so following http://www.machinekit.io/docs/building-from-source/ would not harm...

* Suppose either _pdort2dc.comp_ is in `~/machinekit/src/hal/components` directory.  
In order to build a RT lib out of it I did:
    ````
    $ /usr/bin/comp pdort2dc.comp

    $ gcc -o pdort2dc.o -I. -I/usr/include/xenomai -D_GNU_SOURCE -D_REENTRANT -D__XENO__ \
    -DTHREAD_FLAVOR_ID=2 -DRTAPI -D_GNU_SOURCE -D_FORTIFY_SOURCE=0 -D__MODULE__ -mieee-fp \
    -I/home/cml/machinekit/include -fPIC -g -funwind-tables -Os -c pdort2dc.c

   $ gcc -shared -o pdort2dc.so -fPIC  pdort2dc.o  -Wl,-rpath,/home/cml/machinekit/lib \ 
    -L/home/cml/machinekit/lib -llinuxcnchal -lethercat -lrt
   ````

Next: https://github.com/sirop/EtherCAT_HAL/wiki/How-to-use