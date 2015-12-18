1. Start the Etherlab master
   ````
   sudo /etc/init.d/ethercat start
   ````

2. Run 
   ````
   ./setPDO.sh
   ````
from this repo. This script sets the Rx- and TxPdos.  

3.  Then start `halrun` and do:

````
loadrt /home/cml/machinekit/src/hal/components/pdortapi2dc
loadrt threads name1=test1  period1=250000 # the sync period is 250 us, hard coded in the component
addf pdortapi2dc.0.update test1
show pin
Component Pins:
  Comp   Inst Type  Dir         Value  Name                             Epsilon         Flags
    73        s32   OUT             0  pdortapi2dc.0.actualVelocity                        0
    73        u32   I/O    0x00000000  pdortapi2dc.0.controlWord                           0
    73        u32   OUT    0x00000000  pdortapi2dc.0.statusWord                            0
    73        s32   I/O             0  pdortapi2dc.0.targetVelocity                        0
    73        s32   OUT             0  pdortapi2dc.0.update.time                           0

start
show pin
Component Pins:
  Comp   Inst Type  Dir         Value  Name                             Epsilon         Flags
    73        s32   OUT             0  pdortapi2dc.0.actualVelocity                        0
    73        u32   I/O    0x0000000F  pdortapi2dc.0.controlWord                           0
    73        u32   OUT    0x00001637  pdortapi2dc.0.statusWord                            0
    73        s32   I/O             0  pdortapi2dc.0.targetVelocity                        0
    73        s32   OUT         68728  pdortapi2dc.0.update.time                           0

setp pdort2dc.0.targetVelocity 3000
show pin
Component Pins:
  Comp   Inst Type  Dir         Value  Name                             Epsilon         Flags
    73        s32   OUT          2465  pdortapi2dc.0.actualVelocity                        0
    73        u32   I/O    0x0000000F  pdortapi2dc.0.controlWord                           0
    73        u32   OUT    0x00004637  pdortapi2dc.0.statusWord                            0
    73        s32   I/O          3000  pdortapi2dc.0.targetVelocity                        0
    73        s32   OUT         67851  pdortapi2dc.0.update.time                           0
stop
# delete pdort2dc.0.update may or may not prevent a seg fault.
delf pdortapi2dc.0.update test1
delthread test1
unload all
unload all
exit
````

The issue of possible seg fault might overlapp with https://github.com/machinekit/machinekit/issues/758 .
