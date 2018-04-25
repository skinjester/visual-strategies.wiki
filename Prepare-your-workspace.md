# Your username

All workshop participants have been assigned a username. This username corresponds with a user folder on the server.
1. First we will copy your user folder from the server to the Desktop. Viewing, editing and creation of files (images and scripts) will take place on your laptop. When ready to render images, you will upload the relevant files from your laptop back to the server.
2. Then we will navigate to your user folder with the Terminal, which will allow you to execute the rendering scripts the machine needs to start painting.

# Locate the Desktop in Filezilla
1. In the upper-left panel, navigate to your Desktop folder and select it.
    - **macOS:** this is found at **Users > _yourmacosusername_ > Desktop**
    - **Windows:** in most cases you can scroll to the top of the panel and just click on the Desktop folder shown there.
        - The full path to your Windows Desktop is typically **C: > Users > _yourwindowsusername_ > Desktop**

# Locate your remote user folder in FileZilla

The contents of the server are listed in the panel on the right. The top section of that panel shows the directories on the server, the lower section shows the contents of the selected directory. By default, you start in the root folder (named ubuntu). We can navigate from here to your user folder<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-root-folder.png" vspace="16"/>  

1. in the lower panel, **Double-click** the users directory
2. **Double-click** the folder with your username

# Copy your user folder to the desktop
1. In the left panel, navigate to your Desktop folder and select it.
    - **macOS:** this is found at **Users > _yourmacosusername_ > Desktop**
    - **Windows:** in most cases you can scroll to the top of the panel and click on the Desktop folder. Otherwise full path to this location is usually **C: > Users > _yourwindowsusername_ > Desktop**
2. In the upper-right panel, expand the **ubuntu** folder to show the other folders inside
3. Expand the **users** folder to show a list of individual user folders
4. Select the user folder matching your assigned username
5. Right click on your user folder and select Download
4. The file transfer will begin, in a moment you will see a copy of your user folder appear on the Desktop
Inside your user folder you will see 2 folders. The pictures folder contains the images that neural-style works with. The server renders its output to the temp folder. Note that pictures inside the temp folder tend to be overwritten, so it's always a good idea to save pictures you want to keep to your laptop.<br><img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-user-folders.png" vspace="16"/>  


# Navigate to your user folder in the Terminal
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

