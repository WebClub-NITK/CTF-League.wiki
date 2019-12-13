# Accessing Windows folders/files within **Ubuntu 18.04** App in Windows 10.

>  The Windows drives/partitions are mounted at `/mnt` in the subsystem.
###   You'll find the Windows `C:\` structure at `/mnt/c/` in the Bash environment.
###  For e.g,  to access the default Downloads folder for a user named _shaman_,
  
* use `cd /mnt/c/Users/shaman/Downloads`
  
**OR**
  
* to access a folder named _foo_ in `D:\` drive,
  
* use `cd /mnt/d/foo`
  
  
### Alternatively, In Windows Explorer

1. Hold down `Shift` while right-clicking on your desired Windows folder
2. Select "Open Linux shell here".
> Make sure your Windows is up to date for the above option. (above release version 1809) 
