## Installing VirtualBox
VirtualBox is cross platform and is available for multiple Operating Systems. ReadyNAS OS is 64-bit, and it requires the OS and CPU supports VT-x/AMD-v (and is enabled). You can get the [Download](https://www.virtualbox.org/wiki/Downloads) and install VirtualBox on your computer.



## Installing ReadyNAS OS on VirtualBox
If you have an ARM-based ReadyNAS OS 6 storage system, but want to develop apps for x86-based ReadyNAS OS 6 storage systems, you can set up a virtual machine to emulate an x86 environment.

1. Download the VMDK disk image ([ReadyNASOS-6.6.0-x86_64.vmdk](http://apps.readynas.com/download/ReadyNASOS-6.6.0-x86_64.vmdk))

  For previous firmware versions please see [ReadyNAS OS VMDK Images](https://github.com/ReadyNAS/sdk/wiki/ReadyNAS-OS-VMDK-Images).

2. Click the **New** button on the VirtualBox console to launch the VirtualBox setup wizard.

  The **Name and operating system** screen displays.

3. Complete the fields and click the **Next** button.
  You must select a 64-bit version. If you are using VirtualBox on Windows and only have listings for 32-bit you may have Hyper-V installed.  VirtualBox does not support running 64-bit guests while Hyper-V is enabled.
  Alternatively you may not have virtualization enabled in your BIOS settings.

  ![2015-07-23 13_04_37-Create Virtual Machine](http://apps.readynas.com/pages/wp-content/uploads/2013/09/2015-07-23-13_04_37-Create-Virtual-Machine.png)

4. Set memory to a minimum of 512MB.

  ![2015-07-23 13_05_05-Create Virtual Machine](http://apps.readynas.com/pages/wp-content/uploads/2013/09/2015-07-23-13_05_05-Create-Virtual-Machine.png)

5. In the Hard drive screen, select the Use an existing virtual hard drive file radio button, browse to the directory where you downloaded the ReadyNASOS-6.4.0-x86_64.vmdk file, select the file, and click the **Create** button.

  ![2015-07-23 13_05_31-Create Virtual Machine](http://apps.readynas.com/pages/wp-content/uploads/2013/09/2015-07-23-13_05_31-Create-Virtual-Machine.png)

  The setup wizard closes.

6. Select the newly created VM and click the **Settings** icon.
  The Settings dialog box displays.

7. In the **System** menu, clear the **Floppy** check box and the **Optical** check boxes.

  ![2015-07-23 13_05_58-ReadyNAS OS VM - Settings](http://apps.readynas.com/pages/wp-content/uploads/2013/09/2015-07-23-13_05_58-ReadyNAS-OS-VM-Settings.png)

8. (Optional) Disable audio support.

  ![2015-07-23 13_06_26-ReadyNAS OS VM - Settings](http://apps.readynas.com/pages/wp-content/uploads/2013/09/2015-07-23-13_06_26-ReadyNAS-OS-VM-Settings.png)

9. In the **Storage** menu, remove the IDE controller, then add a virtual hard disk or disks to the SATA controller to emulate hard disk in the ReadyNAS disk slots.

  The VM emulation on ReadyNAS OS has some restriction for disk size. The maximum size is 20GB. The maximum number of disks is 4.

  ![2015-07-23 13_07_14-ReadyNAS OS VM - Settings](http://apps.readynas.com/pages/wp-content/uploads/2013/09/2015-07-23-13_07_14-ReadyNAS-OS-VM-Settings.png)

  ![2015-07-23 13_07_46-ReadyNAS OS VM - Settings](http://apps.readynas.com/pages/wp-content/uploads/2013/09/2015-07-23-13_07_46-ReadyNAS-OS-VM-Settings.png)

  In the following example, two storage devices are attached to the VM. The first storage deivce is a boot device (downloaded VMDK), and the second storage device is an emulated hard disk drive.

  ![2015-07-23 13_08_18-ReadyNAS OS VM - Settings](http://apps.readynas.com/pages/wp-content/uploads/2013/09/2015-07-23-13_08_18-ReadyNAS-OS-VM-Settings.png)

10. Click the **Start** button to launch the VM.
  This process can take a few minutes.

11. Enter **root** at the login prompt.

  ![2015-07-23 13_09_40-ReadyNAS OS VM [Running] - Oracle VM VirtualBox](http://apps.readynas.com/pages/wp-content/uploads/2013/09/2015-07-23-13_09_40-ReadyNAS-OS-VM-Running-Oracle-VM-VirtualBox.png)

12. Enter **password** at the password prompt.
