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

* Suppose  _pdortapi2dc.comp_ is in `~/machinekit/src/hal/components` directory.  
In order to build a RT lib out of it I did:
    ````
    $ /usr/bin/comp pdort2dc.comp

    gcc -o pdortapi2dc.o -I.  -D_GNU_SOURCE -D_REENTRANT -DTHREAD_FLAVOR_ID=2 -DRTAPI \
    -D_GNU_SOURCE -D_FORTIFY_SOURCE=0 -D__MODULE__ - mieee-fp -I/usr/include/linuxcnc \
    -fPIC -g -funwind-tables -Os -c pdortapi2dc.c

    gcc -shared -o pdortapi2dc.so -fPIC  pdortapi2dc.o  -Wl,-rpath,/usr/lib -L/usr/lib -llinuxcnchal -lethercat -lrt
 ````
TODO: _check the usage of libethercat_rtdm.so instead of libethercat.so_ .

* In order to avoid any false "error" messages
copy to to the lib dir of the current RT flavour:
```
   sudo cp pdortapi2dc.so /usr/lib/linuxcnc/xenomai  
```

  

Next: https://github.com/sirop/EtherCAT_HAL/wiki/How-to-use