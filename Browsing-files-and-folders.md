You can create menu items which will create dynamic submenus listing the contents of folders.

Clicking on a folder will open that folder in Windows Explorer, or whichever file explorer software you use - in my case, Directory Opus.

Clicking on a file listed in a submenu will launch that file, just as if you had done so in your file explorer.

**CustomMenu** will automatically assign the appropriate icon to every folder and file that appears in a submenu.

If you choose to browse into subfolders within your designated folder, **CustomMenu** will create a submenu for every folder.

The key to this functionality is to set the Command edit box to the keyword "browse" and the Directory edit box to the path of the folder to be browsed.
The Parameters edit box will contain a file filter, e.g. \*.\* or \*.zip and the optional parameter "+folders".
 
![browsesettings](https://user-images.githubusercontent.com/22550919/212689291-f3bdf414-0c22-4ffd-8f2b-4ffdc740682a.jpg)

If you wish to temporarily turn off browsing into subfolders, +folders can be changed to -folders.

If the Parameters edit box is empty, **CustomMenu** will default to "\*.\* -folders".

You can, if you wish, only show folders (and subfolders) in the submenus. In this case you would specify "+folders -files".

You can omit certain files by their extension: e.g. "\*.\* -\*.ini"

You can list multiple file extension filters: e.g. "\*.avi \*.pdf \*.zip \*.rar"

To setup a quick way to browse any USB drives you might mount, do the following:
![browseusbdrives](https://user-images.githubusercontent.com/22550919/212704335-88c6f66a-4b11-45e1-a064-d3ba674bc5be.jpg)


Create a submenu for each of the most common drive letters that Windows uses for your drives:

![usbdrives](https://user-images.githubusercontent.com/22550919/212704656-1a375a9c-0d2f-42d4-bb7e-dea83614094c.png)

Running the mouse over each drive submenu will quickly show which drive letters are currently in use:

![usbdrives2](https://user-images.githubusercontent.com/22550919/212705019-2992f169-56d6-44a1-b557-4f7b05a479a2.png)

If you want a menu item which will simply open your file explorer in a particular folder (e.g. your downloads folder), use the following example:

![browsefolder](https://user-images.githubusercontent.com/22550919/212708110-02170359-979e-465d-967d-b9aab709b50a.jpg)


