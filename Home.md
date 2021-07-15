# Welcome to the USB-Disk-Ejector wiki!  
#### By Bgbennyboy  
#####[Homepage](Http://quick.mixnmojo.com)

***
![Mainwindow](https://quickandeasysoftware.net/wp/wp-content/uploads/2009/04/1ca2d042_smush_USBDiskEjector.png)

What makes this so useful?

It is quick. Rather than clicking through the "Safely Remove Hardware" dialog you can very quickly remove drives or card media. You can even create shortcuts or hotkeys to eject a drive.

It is simple. The program is designed to be easy to use and its advanced options are hidden so that they dont get in the way.

It is portable. It can be stored and used on a removable device like a pen drive. It can even eject the disk that it is running from. It doesnt require administrator rights and doesnt need installing.

It is flexible. There are many features that can be customised such as hotkeys, positioning, notifications and post-eject actions.

It can be run as a [[command line|CommandLine]] program. The command line options are very flexible, they can be used to:

   - Eject the drive that the program is running from.
   - Eject a drive by specifying a drive letter.
   - Eject a drive by specifying a drive name.
   - Eject a drive by specifying a mountpoint
   - Eject a drive by specifying a partial drive name.

So you could setup a desktop shortcut or bat file to eject a drive. Or if you use a menu such as PStart or the Portable Apps launcher you could use the command line switches so that with one click the menu will exit, the program will run and the drive will be ejected. See the '[[Command Line|CommandLine]]  ' section below for more information.

It can eject disks when Vista cant. In Vista, disks often cant be ejected because they have an open explorer window. Other versions of Windows will close any explorer windows belonging to a disk but Vista often doesnt - so USB Disk Ejector closes does it before ejecting.

It can eject disks when Windows sometimes cant. If any applications are running from a disk then Windows wont be able to eject it. USB Disk Ejector can detect and auto-close any applications running from the disk before ejecting. Please note this closes applications that were launched from the disk not applications that have opened a file on the disk. See the limitations section further down for more information.

It is small. Less than 1MB.

It is open source. All source code can be found on my [USB Disk Ejector Website](https://quickandeasysoftware.net/software/usb-disk-ejector).

[[Versions History and Changelog|History-and-Changelog]]

[[Command Line|CommandLine]]  

[[USB DISK EJECT CONFIGURATION at starting as Gui|USB_Disk_Eject.cfg]]  

[[Known Limitations n' Bugs|Known Limitations n' Bugs]]

### Acknowledgements And Thanks

   - Ejection code is based upon C code by Uwe_Sieber.
   - Ipod icon unknown - please contact me if you are/know the author.
   - Options unit based on code by Sebastián Mayorá
   - Program and drive icon is from the Snow.E2 set by Sascha Höhne.
   - Uses the Jedi Code Library and the JEDI Setup and Config Manager API
   - Uses PNG ImageList by Martijn Saly
   - Uses Virtual Treeview by Mike Lischke (and others)

