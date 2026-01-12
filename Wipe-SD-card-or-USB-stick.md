Windows

o create a partition:

* At a command prompt, type: **DISKPART**
* At the DISKPART prompt, type **LIST DISK** (Note the drive number you wish to manipulate.)
* At the DISKPART prompt, type: **SELECT DISK x** (This selects disk to clean)
* At the DISKPART prompt, type **CLEAN ALL** 
* At the DISKPART prompt, type **EXIT**


MacOS

o In terminal use commands:

* type: **diskutil list** (Note the drive number you wish to manipulate, example /dev/diskXXXX )
* type: **diskutil unmountDisk force /dev/diskXXXX** (This unmounts the disk to clean)
* type **diskutil eraseDisk free EMPTY /dev/diskXXXX** (This erases the disk to clean)






