A brief introduction to **CustomMenu**.

**CustomMenu** allows you to build your perfect custom menu, accessible by right-clicking on your Windows desktop. All your favorite programs, files and Windows functions at your fingertips. A great alternative to the nightmarish clutter of your Windows Start Menu or even your current desktop context menu.

![mainmenu](https://user-images.githubusercontent.com/22550919/203765171-dc616d11-42ff-4db2-accc-9a792352baf6.png)

You can create an unlimited number of menu items, and an unlimited number of submenus which themselves can have an unlimited number of menu items and submenus. Right from the start this a major improvement over the standard Windows desktop menu has which limited support for submenus, and each submenu is limited to just 16 menu items in total! (_i.e. if the Windows desktop menu has a submenu which itself contains a submenu, only the first 16 items defined in the registry across both menus will be displayed; at least one, possibly both, of the submenus will be missing items_). Windows also doesn't show separators in its submenus.

With **CustomMenu** there are no such limitations.

![submenu](https://user-images.githubusercontent.com/22550919/203765487-4c487683-c38a-4932-8fe4-2bb659295856.png)

Right-clicking on any menu will open the **CustomMenu** Configuration ("Config") window. This window is rich in functionality to make building your menu, selecting the required command files, and assigning icons, an absolute pleasure.

 
![config](https://user-images.githubusercontent.com/22550919/203765967-81d08a21-04c9-4fc7-adf2-a67f34eb205f.png)

The config window supports full drag-and-drop from Windows Explorer. Any number of files can be dropped onto the menu tree on the left and **CustomMenu** will create a menu item for each one. As well as executables, you can drag and drop shortcuts onto the Config window and **CustomMenu** will extract the details and automatically fill in the edit boxes for you.

You can also drag and drop files and folders onto the Icon File, Command and Directory edit boxes.

**CustomMenu** comes with it's own Icon Explorer which allows you to browse your entire computer for files which contain icons that you can make use of; for example "shell32.dll" in the Windows\Sytem32 folder.

![iconexplorer](https://user-images.githubusercontent.com/22550919/203767585-6670ba35-eb22-4fd1-aaee-b52cd1e6f5ae.png)

You can even browse folders and, if you wish, subfolders, direct from your desktop, with options to limit what types of files are displayed in the submenus.

For example, here is a Downloads folder, limited to showing only *.pdf files and no subfolders:

![browsepdfs](https://user-images.githubusercontent.com/22550919/203770344-d463b65c-8ac0-42fb-ac84-0c597fb008ba.png)

Alternatively, you can include subfolders and **CustomMenu** will become a live disk-browsing facility, with a submenu for every subfolder it finds:

![browsesubfolders](https://user-images.githubusercontent.com/22550919/203771441-0155a340-2892-4dac-b4d0-1925adf1cdf3.png)

You can even browse an entire drive direct from your desktop:

![browsedrive](https://user-images.githubusercontent.com/22550919/203776322-76ac47e2-7a19-4ae3-ada9-26320dfe7786.png)

Clicking on any folder will open it in Windows Explorer. Clicking on any file will open it, just as if you had double-clicked it in Windows Explorer.


You can have a permanent menu item set up to browse any USB [or other removable] drives. Just set up submenu items for each of the usual drive letters that Windows assigns to your USB sticks and plug-in drives:

![usbdrives](https://user-images.githubusercontent.com/22550919/203798092-9e445980-84c7-4a14-aa1a-f98fa07f63a5.png)

Just attach the drive and immediately begin browsing it straight from your desktop. **CustomMenu** will quickly show which drive letters are not applicable:

![usbdrives2](https://user-images.githubusercontent.com/22550919/203798766-6ae969b4-3e3c-4362-b3f2-09632d8928f7.png)


There is no limit to the number of menu items, submenus or submenu items you can have. However, if a submenu has more than 40 items in it, **CustomMenu** will automatically provide scroll buttons at the bottom of the submenu. Although these buttons _can_ be clicked, if you hover your mouse cursor over either of the buttons, **CustomMenu** will auto-scroll the submenu. Alternatively, you can use the mouse wheel to quickly scroll up and down the submenu:

![scrollbars3](https://user-images.githubusercontent.com/22550919/204085717-8e0b8156-e7e5-4cea-9ed1-4c2afc2882f8.jpg)


**CustomMenu** provides a wealth (literally hundreds) of Windows settings, Control Panel applets, Shell commands, etc. at your fingertips, with numerous categories from which to quickly select and create a menu item:

![windowsettings](https://user-images.githubusercontent.com/22550919/203774732-18ad5966-07f4-4d84-b16d-8107acf50704.png)

While customizing your menu in the Config window, and having saved any changes, you can test your menu directly from the Config window by clicking the "Show Menu" button. The fully-working menu will display alongside the Config window:

![showmenubutton](https://user-images.githubusercontent.com/22550919/203775668-6d473edb-4a39-4139-a806-4a74fa5f8890.png)

_(hint: use the ESCape key to close the menu and re-enable the config window)_

Having created your custom menu you can, if you wish, replace the static part of the normal Windows desktop context menu with your custom menu by clicking the "Write to Desktop Menu" button. A backup .reg file of you current desktop menu will be created first.

![writetoregistry](https://user-images.githubusercontent.com/22550919/203777020-bec5870f-f74a-42ea-a11c-fe131eb849b4.png)

Windows will still add its own context-sensitive items and any other context items that you have registered. But the top of the menu will be your custom menu.

Your custom menu will be displayed whenever you right-click anywhere on the desktop. The Windows desktop menu can still be accessed at any time by holding down a CTRL key and right-clicking the desktop. Also, whenever the **CustomMenu** config window is open, a right-click on the desktop will always show the Windows desktop menu.

Hopefully, this quick overview has given you a taste for what **CustomMenu** can achieve. 

The latest version can be downloaded from the Releases page: https://github.com/BazzaCuda/CustomMenu/releases

See also Getting Started: https://github.com/BazzaCuda/CustomMenu/wiki/Getting-Started

Any issues, questions or suggestions, drop a comment in Discussions: https://github.com/BazzaCuda/CustomMenu/discussions 
