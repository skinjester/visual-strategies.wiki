# Download the software
## Step 1. Download the server access key  
Save the server access key to the Desktop:  
Right click on the link below and choose _Save link as..._   
[synthetic_rsa.ppk](http://skinjester.com/workshop/synthetic_rsa.ppk) 

<img src="https://github.com/skinjester/visual-strategies/blob/master/saveas-putty.png"/>
<img src="https://github.com/skinjester/visual-strategies/blob/master/save-to-desktop-dialog.png"/>

## Step 2. Download PuTTY (a free and open-source terminal emulator)  
Save the PuTTY installer to the Desktop:  
Right click on the link below and again choose _Save link as..._   
[putty-64bit-0.70-installer.msi](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.70-installer.msi)

When the download is complete, the installer will appear on your Desktop  

<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-icon.png" />
 
## Step 3. Download FileZilla (a free and open-source FTP application)  
Save the FileZilla installer to the Desktop:   
Right click on the link below and choose _Save link as..._   
[FileZilla_3.32.0_win64-setup.exe](https://dl2.cdn.filezilla-project.org/client/FileZilla_3.32.0_win64-setup.exe)  

When the download is complete, the installer will appear on your Desktop  

<img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-icon.png" />  

# Install the software  
## Step 4. Install PuTTY  
Double-click on the PuTTY installer to launch it, and click through the prompts to accept the default options for installation. When Windows asks "Do you want to allow this app to make changes to your PC?", choose **Yes**

<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-1.png" />
<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-2.png" />
<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-3.png" />
<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-4.png" />
<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-5.png" />

## Step 5. Configure PuTTY to connect with our graphics server
Locate the software on your computer. Click on the Start Menu and scroll through the list of programs until you find the Putty folder (this listing is usually alphabetical.)

<img src="https://github.com/skinjester/visual-strategies/blob/master/windows-start-putty.png" /><br>

Expand the folder, and click on the icon labeled "PuTTY":  

<img src="https://github.com/skinjester/visual-strategies/blob/master/windows-start-putty-2.png" /><br> 

When PuTTY launches, you will see the configuration dialog:  

<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-config-1.png" /><br><br> 


### Step 6. Connect to EC2 server with PuTTY  
In the Category pane on the left, choose **Session** and complete the following fields:  
1. For **Host Name**, enter `ubuntu@ec2-35-167-188-17.us-west-2.compute.amazonaws.com` (copy this and paste it into the text field)  
2. Ensure that **Port** is 22
3. Under **Connection type,** select SSH  

The dialog should now look like this:  
<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-config-2.png" /><br> 

In the Category pane on the left, expand **Connection,** expand **SSH,** and then choose** Auth.** Complete the following:
1. Choose **Browse.** then navigate to the Desktop and select the server key you previously downloaded (named synthetic_rsa.ppk)
2. **Open** it.

The dialog should now look like this:  
<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-config-3.png" /><br> 

To save this configuration, in the Category pane on the left, choose **Session** again.
1. Enter a name for this configuration in **Saved Sessions** and **Save** it  

<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-config-4.png" /><br> 

Now choose Open (at the bottom of the dialog) to connect with the server. 

<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-config-5.png" /><br>  

Because this is the first time you have connected to this server, PuTTY displays a security alert that asks whether you trust the host you are connecting to. Choose **Yes.**  

<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-config-6.png" /><br> 

You are now connected to the server. The configuration window is replaced by a UNIX command line. 

<img src="https://github.com/skinjester/visual-strategies/blob/master/putty-config-6.png" /><br>  

To verify that everything is working, type the following into the command line:  
`nvidia-smi`  

If everything is OK you will see a short readout scroll past the command line. Congratulations! You are now running UNIX remotely on a supercomputer somewhere in the cloud.


6. Download Filezilla
7. Install Filezilla
8. Configure Filezilla to connect with EC2 server
9. Connect to EC2 server with Filezilla

questions:
1. where do I find access key?
2. where do I find PuTTY?
3. where do I find Filezilla?
4. what do I do after I connect to EC2 server with Filezilla?
    1. look through the filesystem
    2. drag and drop a file to the filesystem (what file? where?)
5. what do I do after I connect to EC2 server with PuTTY
    1. list the file directory
    1. run a sample script to build confidence by doing


**Get PuTTY**
To create a command line interface we will need to download PuTTY:  
[PuTTY](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.70-installer.msi)

**Get the ID of the instance**  





### Step 4. Install PuTTY
### Step 5. Configure PuTTY to connect with our graphics server
### Step 6. Connect to EC2 server with PuTTY  


6. Download Filezilla
7. Install Filezilla
8. Configure Filezilla to connect with EC2 server
9. Connect to EC2 server with Filezilla

questions:
1. where do I find access key?
2. where do I find PuTTY?
3. where do I find Filezilla?
4. what do I do after I connect to EC2 server with Filezilla?
    1. look through the filesystem
    2. drag and drop a file to the filesystem (what file? where?)
5. what do I do after I connect to EC2 server with PuTTY
    1. list the file directory
    1. run a sample script to build confidence by doing


**Get PuTTY**
To create a command line interface we will need to download PuTTY:  
[PuTTY](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.70-installer.msi)

**Get the ID of the instance**  



