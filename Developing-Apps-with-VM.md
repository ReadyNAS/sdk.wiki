It’s easy to set up a development environment in a virtual machine with  [virtual disk image (VDI) for VirtualBox](http://apps.readynas.com/download/RN-APP-DEV-VDI.zip), which is based on LUbuntu 13.04.

ReadyNAS OS 6 and LUbuntu do not necessarily use the identical libraries, NETGEAR created a change root environment within LUbuntu that contains the same libraries as ReadyNAS OS 6 firmware. Use the change root environment to compile your apps.Because they are installed outside of the change root environment, you can install any tools, including X-Windows based applications, such as Emacs, Eclipse, and so on, without affecting build environment.
<img style="float: left;" src="http://apps.readynas.com/pages/wp-content/uploads/2013/09/VM-Struct.svg" width="100%" height="350">


### To set up a VM development environment:

1. Download and extract VDI image.

  The VDI image is available from [virtual disk image (VDI) for VirtualBox](http://apps.readynas.com/download/RN-APP-DEV-VDI.zip). The file is about 800MB. The unzipped file is called `RN-APP-DEV.vdi`.

2. Create a VM.

  Launch VirtualBox and click the **New** button. The Create Virtual Machine wizard launches. Complete the fields in the **Name and operating system** screen.
![VM-Step1](http://apps.readynas.com/pages/wp-content/uploads/2013/09/VM-Step1.png)

3. Select `RN-APP-DEV.vdi` as the first disk.

  In the Hard drive screen, select the **Use an existing virtual hard drive file** radio button, browse to `RN-APP-DEV.vdi`, and click the **Create** button.
![VM-Step2](http://apps.readynas.com/pages/wp-content/uploads/2013/09/VM-Step2.png)

4. Confirm that the `RN-APP-DEV.vdi` is in the Storage Tree.
![VM-Step3](http://apps.readynas.com/pages/wp-content/uploads/2013/09/VM-Step3.png)

5. Click the **Start** button to launch the VM.

6. Log in to LUbuntu with the following case-sensitive credentials:

  * **User name:** *readynas*
  * **Password:** *password*
  ![VM-Step4](http://apps.readynas.com/pages/wp-content/uploads/2013/09/VM-Step4.png)

7. Open the terminal tool.
  Click the icon in the lower-left corner.
![VM-Step5](http://apps.readynas.com/pages/wp-content/uploads/2013/09/VM-Step5.png)

8. Enter the following commands to extract the SDK package and build examples.
  ```
  tar xjf readynasos-apps-sdk_102.tbz
  cd apps-sdk/examples
  .build.sh
  ```
![VM-Step6](http://apps.readynas.com/pages/wp-content/uploads/2013/09/VM-Step6.png)

9. Change to the `~/app-sdk/examples` directory and use  the `./build.sh` script to build all packages.
  This process can take some time and might generate some warnings, which you can ignore.

  After the script completes, the files in red in the following image are created.
![VM-Step7](http://apps.readynas.com/pages/wp-content/uploads/2013/09/VM-Step7.png)

10. Install the Debian apps onto your ReadyNAS OS 6 storage system.

  From the local admin page on your ReadyNAS storage system, navigate to Apps tab and click the **Upload** button.

11. Develop your apps.

  If you have questions, please visit the *ReadyNAS forum*. Other members of the developer community might be able to help you. You can also contact NETGEAR’s developer support team at <devreadynas@netgear.com>.
