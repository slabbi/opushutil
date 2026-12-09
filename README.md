# Workaround for the opushutil.exe error (Windows 11, MS Office)

opushutil.exe (Office Push Notifications Utility) frequently crashes on Windows 11.
It is a legitimate Microsoft Office / Microsoft 365 component responsible for push notifications. 
Many users encounter the error “Office Push Notifications Utility Assembly has stopped working,” application crashes in Event Viewer (often involving KERNELBASE.dll), and occasional freezes or high CPU. 

The issue commonly appeared after certain Office updates (around early 2025) and is not resolved by standard Office repairs.

The usual advice is:
* Repair Microsoft 365 / Office (first try “Quick Repair”, then “Online Repair”)
* Scan for adware/malware
* Uninstall recent Windows updates
* Run  "DISM /Online /Cleanup-Image /RestoreHealth" and then "sfc /scannow"
* rename the file

In practice, these steps do not solve the problem. The crash continues after certain Office updates, and a repair often just restores the faulty file without fixing the underlying issue.

The only reasonably effective workaround so far is to delete or rename the file opushutil.exe (e.g. to opushutil_orig.exe) and, if needed, replace it with an empty dummy file of the same name. 
This stops the error message from appearing. However, Office or a scheduled task sometimes restores the original file, so the process may need to be repeated.

Instead of renaming the file, I replaced it with an empty Windows executeable.
The code is incredibly simple: an empty WinMain() with a "return true;" (guaranteed generated without using AI).

The entire code is public domain.
If Microsoft is reading this: you are welcome to use the file for free and help many Office users.

# Compiler

Any C/C++ compiler can be used. When compiling the code, a Windows application must be generated, not a console application. 
With the latter, a console window would briefly appear at system startup, which is undesirable. 
Bug reports are welcome.
