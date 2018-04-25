All workshop participants have been assigned a username. This username corresponds with a user folder on the server. Now we will copy this user folder to the Desktop. Viewing, editing and creation of files (images and scripts) will take place on your laptop. When ready to render images, you will upload the relevant files from your laptop back to the server.

# Find your user folder in FileZilla
The contents of the server are listed in the panel on the right. The top section of that panel shows the directories on the server, the lower section shows the contents of the selected directory. By default, you start in the root folder. We can navigate from here to your user folder<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-root-folder.png" vspace="16"/>  

1. in the lower panel, **Double-click** the users directory
2. **Double-click** the folder with your username

Inside your user folder you will see 2 folders. The pictures folder contains the images that neural-style works with. The server renders its output to the temp folder. Note that pictures inside the temp folder tend to be overwritten, so it's always a good idea to save pictures you want to keep to your laptop.<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-user-folders.png" vspace="16"/>  

# Copy the pictures folder to your laptop
It's easier to review and manage pictures on your laptop than on the server. We'll work with pictures locally and upload any changes or new material to the server.

1. **Right-click** on the pictures folder and select **Download**
2. The pictures folder appears on the desktop

## Find your user folder in the Terminal
In FileZilla you may have noticed a few files in your user folder in addition to the pictures and temp folders. These are rendering scripts. To start painting a picture you will type the name of these files into a Terminal window, but first you will need to point the terminal to your user folder

1. Click anywhere inside the Terminal window to make it active
2. Type this command:
`cd users`
3. Type this command, and replace USERNAME with the username you were given
'cd USERNAME`
for example, if your username is tiger, you should type:
'cd tiger'
4. Now the the following command, this will list the contents of your user folder:
'll'<br><img src="https://github.com/skinjester/visual-strategies/blob/master/cli-user-folder.png" vspace="16"/>  

