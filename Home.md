# Welcome to the Category wiki!

## UIDevice+UIDeviceCategory.h
   1. +(float)systemVersionNumber method
      * convert systemVersion String to Float Number.
      * the float version number componets:major.miorpatch,e.g"10.3.1"-->10.3100
      * we can use the float number to compare,and there is no bug.
   2. discussion: do not using systemVersion String to compare.it is easy being wrong.