To connect with the server we will download, install and configure:
- A **server access key**, which serves as a kind of password for logging in to the server.
- **PuTTY,** an open source terminal emulator. This provides a command prompt to the server which lets you start, stop and monitor the image rendering process. 
- **FileZilla,** an open source file transfer application. This provides a drag and drop interface for transferring files between the server and your laptop. 
- _Optional._ **Sublime Text**, a fantastic text editor. This will allow you to edit the rendering scripts we'll be using during the workshop

Read through these configuration steps. If you feel that it might take you a while to step through them, let me know. I would be happy to configure your machine for you. All the software used is either open source or from a trusted provider. I want to make the best use of your time while you're here and introduce you to the neural net we'll use to make artwork.

# Download the software  
**Save the server access key to the Desktop:**  
- Right click on the link below and choose _Save link as..._:  
[synthetic_rsa.ppk](http://skinjester.com/workshop/synthetic_rsa.ppk)   
 
**Save the PuTTY installer to the Desktop:**  
- Right click on the link below and choose _Save link as..._   
[putty-64bit-0.70-installer.msi](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.70-installer.msi)  

**Save the FileZilla installer to the Desktop:**   
- Right click on the link below and choose _Save link as..._   
[FileZilla_3.32.0_win64-setup.exe](https://dl2.cdn.filezilla-project.org/client/FileZilla_3.32.0_win64-setup.exe) 

## You will need a text editor
Do you already use a text editor? If so, you can skip this step. If you've never installed a text editor before, or aren't sure if you have one installed already, you can download one here:

**Save the Sublime Text installer to the Desktop:**   
- Right click on the link below and choose _Save link as..._   
[Sublime Text Build 3143 x64 Setup.exe](https://download.sublimetext.com/Sublime%20Text%20Build%203143%20x64%20Setup.exe) 


# Install PuTTY 
1. Find the PuTTY installer on the desktop and launch it<br><img src="https://github.com/skinjester/visual-strategies/blob/master/putty-installer-icon.png" vspace="16"/> 

2. Step through the installation process by pressing **Next**, etc…
4. Press **Yes** when Windows asks _Do you want to allow this app to make changes to your PC?_<br><img src="https://github.com/skinjester/visual-strategies/blob/master/UAC-dialog-2.png" vspace="16"/>

## Configure PuTTY  
1. Locate the application on your computer.
    - Click **Start** <img src="https://github.com/skinjester/visual-strategies/blob/master/windows-icon-16px.png"/> and scroll through the list until you find the **PuTTY folder**<br><img src="https://github.com/skinjester/visual-strategies/blob/master/windows-start-putty.png" vspace="16"/>   

    - Expand the folder, and launch **PuTTY**<br><img src="https://github.com/skinjester/visual-strategies/blob/master/windows-start-putty-2.png" vspace="16"/>   

2. The Configuration Window opens. In the left panel, choose **Session** and complete the following fields: 
    - **Host Name:** `ubuntu@ec2-34-212-90-250.us-west-2.compute.amazonaws.com`  
(copy this and paste it into the text field)
    - **Port:** `22` 
    - **Connection type:** `SSH`<br><img src="https://github.com/skinjester/visual-strategies/blob/master/putty-config-a.png" vspace="16"/>
 
5. In left panel, select **Connection,** then **SSH,** then **Auth**
    - Click the **Browse** button<br><img src="https://github.com/skinjester/visual-strategies/blob/master/putty-config-c.png" vspace="16"/>

    - A file dialog opens. Navigate to the Desktop and select the **Server Key** (synthetic_rsa.ppk)<br><img src="https://github.com/skinjester/visual-strategies/blob/master/file-dialog-2.png" vspace="16"/>

## Connect to the server with PuTTY   
1. Click on the **Open** button at the bottom of the PuTTY window
2. Click **Yes** in the security alert PuTTY displays<br><img src="https://github.com/skinjester/visual-strategies/blob/master/putty-security-alert.png" vspace="16"/>

## You have connected to the server with PuTTY  
The configuration window is replaced by a UNIX command line.<br><img src="https://github.com/skinjester/visual-strategies/blob/master/cli-1.png" vspace="16"/>

# Install FileZilla  
1. Find the FileZilla installer on the desktop and launch it<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-icon.png" vspace="16"/> 

2. Press **Yes** when Windows asks _Do you want to allow this app to make changes to your PC?_<br><img src="https://github.com/skinjester/visual-strategies/blob/master/FileZilla-UAC.png" vspace="16"/>

3. Step through the installation process by pressing **Next**, etc…
4. FileZilla launches when installation completes

## Configure FileZilla  
1. From the program menu select **Edit > Settings**
2. In the Settings window select **Connections > SFTP**
3. Click the **Add key file** button  
    - A file dialog opens. Navigate to the Desktop and **Open** the **Server Key** (synthetic_rsa.ppk)<br><img src="https://github.com/skinjester/visual-strategies/blob/master/file-dialog-2.png" vspace="16"/>  

4. Click the **OK** button to exit the Settings window
5. From the program menu select **File > Site Manager**
6. The Site Manager window opens. Click the **New Site** button
7. Complete the following fields:
    - **Host:** `ec2-34-212-90-250.us-west-2.compute.amazonaws.com` (copy this and paste into the field)
    - **Protocol:** SFTP
    - **Logon Type:** Normal
    - **User:** `ubuntu`
    - **Password:** clear the default value so that this field is empty<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-site-manager.png" vspace="16"/>  

## Connect to the server with FileZilla   
1. Click the **Connect** button at the bottom of the Site Manager window
2. Click **OK** in the security alert FileZilla raises when you first connect<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-unknown-host.png" vspace="16"/>

## You have connected to the server with FileZilla  
FileZilla shows the files on the server in the panel on the right<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-remote.png" vspace="16"/>

# Install Sublime Text
_Do you already use a text editor? If so, you can skip this step._
1. Find the FileZilla installer on the desktop and launch it<br><img src="https://github.com/skinjester/visual-strategies/blob/master/sublime-text-installer.png" vspace="16"/> 
2. Follow the installation prompts and confirm everything

# Setup for Windows completed  
You are now ready to [Prepare your workspace](https://github.com/skinjester/visual-strategies/wiki/Prepare-your-workspace)