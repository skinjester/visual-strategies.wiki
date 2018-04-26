# Your username
<img src="https://github.com/skinjester/visual-strategies/blob/master/octopus1.jpg" vspace="16"/>

All workshop participants have been assigned a username. This username corresponds with a user folder on the server.
1. Using FileZilla you will copy your (remote) user folder from the server to the Desktop. Viewing, editing and creation of files will take place locally on your laptop. When ready to render new images, you will upload the relevant files from your laptop to your (remote) user folder.
2. We will navigate to your (remote) user folder in the Terminal window, which allows you to execute the rendering scripts inside.

# FileZilla user interface
Your FileZilla window will resemble these screenshots after completing the steps that follow:
1. Left panel will show your Desktop
2. Right panel will shows your (remote) user folder

## macOS
<img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-macos1.png" vspace="16"/>

## Windows
<img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-windows.png" vspace="16"/>

# Locate the Desktop in Filezilla
1. In the upper-left panel, navigate to your Desktop folder and **select** it.
    - **macOS:** this is found at **Users > _yourmacosusername_ > Desktop**
    - **Windows:** in most cases you can scroll to the top of the panel and **select** the Desktop folder
        - The full path to your Windows Desktop is typically **C: > Users > _yourwindowsusername_ > Desktop**

# Locate your remote user folder in FileZilla

The contents of the server are listed in the panel on the right. The top section of that panel shows the directories on the server, the lower section shows the contents of the selected directory. By default, you start in the root folder (named **ubuntu**). We can navigate from here to your user folder  

1. In the upper-right panel, **Double-click** to expand the **ubuntu** folder
2. **Double-click** to expand the **users** folder, which will show the list of individual user folders

# Copy your user folder to the Desktop

1. Take a look at the left-panel to verify that it's showing your **Desktop.** 
1. In the right-panel **select** the user folder matching your assigned username
2. **Right-click > Download ** your user folder

The file transfer begins; in a moment you will see a local copy of your user folder appear on the Desktop. Inside this user folder you will see 3 folders and a couple of files.
- **pictures:** contains Content and Style images. Several samples are provided to get you started.
- **temp:** contains rendered output. At the moment, this is empty as we haven't yet rendered anything.
- **etc:** ignore
- **render-512.sh:** this script renders 512px images (measured on the long side)
- **render-2048.sh:** this script renders 2048px images (measured on the long side)

# Locate your (remote) user folder in the Terminal
The Terminal is used to launch rendering scripts. You'll need to point it to your (remote) user folder so it can work with your content.<br><img src="https://github.com/skinjester/visual-strategies/blob/master/cli-ui-1.png" vspace="16"/> 
1. **Click** anywhere inside the Terminal window to make it active
2. **Type** this command:
```shell
cd users
```
3. Now **type** this command, replacing username with the username you were given:<br>_For example, if your username is **tiger**, you should type:_ `cd tiger`  
```shell
cd username
```
4. Finally, **type** the the following command, which lists the contents of your user folder:
```shell
ll
```
<img src="https://github.com/skinjester/visual-strategies/blob/master/cli-user-folder-2.png" vspace="16"/> 

# Workspace preparation completed
You are now ready to [Create your first image](https://github.com/skinjester/visual-strategies/wiki/Create-your-first-image)