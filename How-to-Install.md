### How to Install:

It is important that you follow these instructions as it is not a good idea to have two different ApplePS2Controller.kexts under different names.  Originally the Voodoo code was packaged as ApplePS2Controller.kext as it was based on code originally from Apple.  Newer versions, including this one are called VoodooPS2Controller.kext.

So here is the instructions:

- remove /S/L/E/ApplePS2Controller.kext (sudo rm -rf /System/Library/Extensions/ApplePS2Controller.kext).  You can also do this via Finder if you prefer.
- install AppleACPIPS2Nub.kext and VoodooPS2Controller.kext using your favorite Kext installer (I generally use Kext Wizard)
- optional: rebuild permissions and kernel cache (again, using Kext Wizard)
- reboot