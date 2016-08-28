# CodeShot Options Overview

Specify the default image format to capture the x64dbg screen to:

![](https://s20.postimg.org/3u78ads65/cs_imageoptions.png) 

_Experimental_ exclude certain areas of the x64dbg screen - possibly more options may be added in future depending on future updates to x64dbg to support currently selected tab/view and widget dimensions.

![](https://s20.postimg.org/e1prmsee5/cs_captureoptions.png)

Filename to output to can be include the current address of the module, the date and time and a seperate sub folder based on current module:

![](https://s20.postimg.org/6n0fuesil/cs_filenameoptions.png)

Other options like shutter camera sound and support for the extra toolbar button:

![](https://s20.postimg.org/3vh63stzx/cs_otheroptions.png)

#CodeShot Toolbar Button

![](https://s20.postimg.org/mp7kejhlp/cs_toolbar_button.png) The optional toolbar button allows quick access to taking a codeshot, either by clicking on the main toolbar button, or selecting the dropdown menu and selecting the file format to capture to. 


![](https://s20.postimg.org/3y5n4dn19/cs_toolbar_button_dropdownmenu.png)

When the toolbar is installed, it supports hotkeys to capture images: 
* `Ctrl + Printscreen` will capture to the default image format
* `Ctrl + 1` will capture the x64dbg screen to png file
* `Ctrl + 2` will capture the x64dbg screen to a jpeg file
* `Ctrl + 3` will capture the x64dbg screen to a bitmap file.

# Additional Information
The CodeShot options dialog uses the [ModernUI](https://github.com/mrfearless/ModernUI) controls for win32 assembler framework
