To connect with the server we will download, install and configure:
- A **server access key**, which serves as a kind of password for logging in to the server.
- **FileZilla,** an open source file transfer application. This provides a drag and drop interface for transferring files between the server and your laptop. 

We will then configure:
- **Terminal,** a built-in Apple utility which provides a command line interface for UNIX operating systems

## Download the software  
**Save the server access key to the Desktop:**  
- Right click on the link below and choose _Save link as..._:  
[synthetic_rsa.pem](http://skinjester.com/workshop/synthetic_rsa.pem)   
 
**Save the FileZilla installer to the Desktop:**   
- Right click on the link below and choose _Save link as..._   
[FileZilla_3.32.0_macosx-x86.app.tar.bz2](https://dl1.cdn.filezilla-project.org/client/FileZilla_3.32.0_macosx-x86.app.tar.bz2)  

## Install FileZilla  
1. Find the FileZilla installer on the desktop and launch it<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-icon.png" vspace="16"/> 

2. Press **Yes** when Windows asks _Do you want to allow this app to make changes to your PC?_<br><img src="https://github.com/skinjester/visual-strategies/blob/master/FileZilla-UAC.png" vspace="16"/>

3. Step through the installation process by pressing **Next**, etc…
4. FileZilla launches when installation completes

**Configure FileZilla**  
1. From the program menu select **Edit > Settings**
2. In the Settings window select **Connections > SFTP**
3. Click the **Add key file** button  
    - A file dialog opens. Navigate to the Desktop and **Open** the **Server Key** (synthetic_rsa.ppk)<br><img src="https://github.com/skinjester/visual-strategies/blob/master/file-dialog-2.png" vspace="16"/>  

4. Click the **OK** button to exit the Settings window
5. From the program menu select **File > Site Manager**
6. The Site Manager window opens. Click the **New Site** button
7. Complete the following fields:
    - **Host:** `ec2-35-167-188-17.us-west-2.compute.amazonaws.com` (copy this and paste into the field)
    - **Protocol:** SFTP
    - **Logon Type:** Normal
    - **User:** `ubuntu`
    - **Password:** clear the default value so that this field is empty<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-site-manager.png" vspace="16"/>  
8. Click the **Connect** button
9. Click **OK** in the security alert FileZilla raises when you first connect<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-unknown-host.png" vspace="16"/>

**You have connected to the server**  
FileZilla shows the files on the server in the panel on the right<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-remote.png" vspace="16"/> . 

## Configure the Terminal
  