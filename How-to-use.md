1. Start the Etherlab master
   ````
   sudo /ewtc/init.d/ethercat start
   ````

2. Run 
   ````
   ./setPDO.sh
   ````
from this repo. This script sets the Rx- and TxPdos.  

3.  Then start `halrun` and do:

````
loadrt /home/cml/machinekit/src/hal/components/pdort2dc
# At this point there might be a false positive like:
# stat: No such file or directory
# <stdin>:1: module '/home/cml/machinekit/src/hal/components/pdort2free' not loaded
loadrt threads name1=test1 fp1=0 period1=250000 # the sync period is 250 us, hard coded in the component
addf pdort2dc.0.update test1
show pin
Component Pins:
  Comp   Inst Type  Dir         Value  Name                             Epsilon         Flags
    73        s32   OUT             0  pdort2dc.0.actualVelocity                        0
    73        u32   I/O    0x00000000  pdort2dc.0.controlWord                           0
    73        u32   OUT    0x00000000  pdort2dc.0.statusWord                            0
    73        s32   I/O             0  pdort2dc.0.targetVelocity                        0
    73        s32   OUT             0  pdort2dc.0.update.time                           0

start
show pin
Component Pins:
  Comp   Inst Type  Dir         Value  Name                             Epsilon         Flags
    73        s32   OUT             0  pdort2dc.0.actualVelocity                        0
    73        u32   I/O    0x0000000F  pdort2dc.0.controlWord                           0
    73        u32   OUT    0x00001637  pdort2dc.0.statusWord                            0
    73        s32   I/O             0  pdort2dc.0.targetVelocity                        0
    73        s32   OUT         68728  pdort2dc.0.update.time                           0

setp pdort2dc.0.targetVelocity 3000
show pin
Component Pins:
  Comp   Inst Type  Dir         Value  Name                             Epsilon         Flags
    73        s32   OUT          2465  pdort2dc.0.actualVelocity                        0
    73        u32   I/O    0x0000000F  pdort2dc.0.controlWord                           0
    73        u32   OUT    0x00004637  pdort2dc.0.statusWord                            0
    73        s32   I/O          3000  pdort2dc.0.targetVelocity                        0
    73        s32   OUT         67851  pdort2dc.0.update.time                           0
stop
delf pdort2dc.0.update test1 # delete pdort2dc.0.update may or may not prevent a seg fault.
unload all
exit
````

The issue of possible seg fault might overlapp with https://github.com/machinekit/machinekit/issues/758 .
