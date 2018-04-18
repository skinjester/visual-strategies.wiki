To connect with the server we will download, install and configure:
- A **server access key**, which serves as a kind of password for logging in to the server.
- **PuTTY,** an open source terminal emulator. This provides a command prompt to the server which lets you start, stop and monitor the image rendering process. 
- **FileZilla,** an open source file transfer application. This provides a drag and drop interface for transferring files between the server and your laptop. 

## Download the software  
**Save the server access key to the Desktop:**  
1. Right click on the link below and choose _Save link as..._:  
[synthetic_rsa.ppk](http://skinjester.com/workshop/synthetic_rsa.ppk)   
 
**Save the PuTTY installer to the Desktop:**  
1. Right click on the link below and choose _Save link as..._   
[putty-64bit-0.70-installer.msi](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.70-installer.msi)  

**Save the FileZilla installer to the Desktop:**   
1. Right click on the link below and choose _Save link as..._   
[FileZilla_3.32.0_win64-setup.exe](https://dl2.cdn.filezilla-project.org/client/FileZilla_3.32.0_win64-setup.exe)  

## Install the software  
**Install PuTTY**  
1. Double-click on the PuTTY installer to launch it.
2. Click through the installation prompts to accept the default options.
3. When Windows asks "Do you want to allow this app to make changes to your PC?", choose **Yes**  

**Configure PuTTY**
1. Locate the application on your computer. Click on the Start Menu and scroll through the list of programs until you find the Putty folder (this listing is usually alphabetical.)
2. Expand the folder, and click on the icon labeled "PuTTY" 
3. When PuTTY launches, the configuration dialog appears
4. In the Category pane on the left, choose **Session** and complete the following fields: 
    - **Host Name:** `ubuntu@ec2-35-167-188-17.us-west-2.compute.amazonaws.com`  
(copy this and paste it into the text field)
    - **Port:** `22` 
    - **Connection type:** `SSH`  
5. In the Category pane on the left, expand **Connection,** expand **SSH,** and then choose** Auth.** Complete the following:
    - Choose **Browse.** then navigate to the Desktop and select the server key you previously downloaded (named synthetic_rsa.ppk)
    - **Open** it.  