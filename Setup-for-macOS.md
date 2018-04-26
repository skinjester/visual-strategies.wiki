[Download the Software](#download-the-software)   
[Install FileZilla](#install-filezilla)  
[Setup the Terminal](#setup-the-terminal)  
[Prepare your workspace](#prepare-your-workspace)

# Download the software
To connect with the server we will download
- A **server access key**, which serves as a kind of password for logging in to the server.
- **FileZilla,** an open source file transfer application. This provides a drag and drop interface for transferring files between the server and your laptop. 
- **Terminal,** a built-in Apple utility which provides a command line interface for UNIX operating systems
  
**Save the server access key to the Desktop:**  
- Right click on the link below and choose _Save link as..._:  
[synthetic_rsa.pem](http://skinjester.com/workshop/synthetic_rsa.pem)   
 
**Save the FileZilla installer to the Desktop:**   
- Right click on the link below and choose _Save link as..._   
[FileZilla_3.32.0_macosx-x86.app.tar.bz2](https://dl1.cdn.filezilla-project.org/client/FileZilla_3.32.0_macosx-x86.app.tar.bz2)  

# Install FileZilla  
1. Find the FileZilla installer on the Desktop and double-click<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-macos-icon.png" vspace="16"/> 

2. The application appears on the Desktop. Double-click to launch it<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-macos-app-icon.png" vspace="16"/>

3. Click **Open** when MacOS asks if you are sure you want to open this application<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-macos-alert-2.png" vspace="16"/> . 

4. FileZilla launches when installation completes

## Configure FileZilla 
1. From the program menu select **FileZilla > Settings**
2. In the Settings window select **Connections > SFTP**
3. Click the **Add key file** button  
    - A file dialog opens. Navigate to the Desktop and **Open** the server access key (synthetic_rsa.pem)<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-macos-settings-1.png" vspace="16"/>  

4. Click the **OK** button to exit the Settings window
5. From the program menu select **File > Site Manager**
6. The Site Manager window opens. Click the **New Site** button
7. Complete the following fields:
    - **Host:** `ec2-35-167-240-54.us-west-2.compute.amazonaws.com` (copy this and paste into the field)
    - **Protocol:** SFTP
    - **Logon Type:** Normal
    - **User:** `ubuntu`
    - **Password:** clear the default value so that this field is empty<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-macos-settings-2.png" vspace="16"/> 

## Connect to the server with FileZilla    
1. Click the **Connect** button at the bottom of the Site Manager window
2. Click **OK** in the security alert FileZilla raises when you first connect<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-macos-settings-3.png" vspace="16"/>

## You have connected to the server with FileZilla
FileZilla shows the files on the server in the panel on the right<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-macos-ui.png" vspace="16"/>     

# Setup the Terminal
1. Find the Terminal utility by clicking the Search icon in the menu bar at the top right of your screen<br><img src="https://github.com/skinjester/visual-strategies/blob/master/search.png" vspace="16"/> 

2. The search box appears<br><img src="https://github.com/skinjester/visual-strategies/blob/master/search-box.png" vspace="16"/> 

3. Type the word `Terminal` and a list of search results is returned<br><img src="https://github.com/skinjester/visual-strategies/blob/master/search-results.png" vspace="16"/> 

4. Double-click **Terminal.app** to launch it and the Terminal window opens<br><img src="https://github.com/skinjester/visual-strategies/blob/master/terminal-window.png" vspace="16"/> 

## Connect to the server with the Terminal    
1. **Copy** this command: `cd ./Desktop`
    1. **Click** anywhere in the Terminal window
    1. **Right-click > Paste**
    1. Press **Enter**<br><img src="https://github.com/skinjester/visual-strategies/blob/master/terminal-paste.png" vspace="16"/><img src="https://github.com/skinjester/visual-strategies/blob/master/terminal-paste-1.png" /><img src="https://github.com/skinjester/visual-strategies/blob/master/terminal-paste-2.png" />

4. **Copy** this command `chmod 400 synthetic_rsa.pem`
    1. **Click** anywhere in the Terminal window
    1. **Right-click > Paste** then press **Enter** <br><img src="https://github.com/skinjester/visual-strategies/blob/master/terminal-chmod.png" vspace="16"/>

5. **Copy** this command `ssh -i "synthetic_rsa.pem" ubuntu@ec2-35-167-240-54.us-west-2.compute.amazonaws.com`
    1. **Click** anywhere in the Terminal window
    1. **Right-click > Paste** then press **Enter**
    1. Type `yes` in response to the security warning that appears, then press **Enter** <br><img src="https://github.com/skinjester/visual-strategies/blob/master/terminal-2.png" vspace="16"/>

## You have connected to the server with the Terminal  
<img src="https://github.com/skinjester/visual-strategies/blob/master/terminal-connected.png" vspace="16"/>  

# Setup for macOS completed  
You are now ready to [Prepare your workspace](https://github.com/skinjester/visual-strategies/wiki/Prepare-your-workspace)