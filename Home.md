# LDPartEditor User Manual (Work In Progress)

***
This manual does not cover all [official LDraw specifications](http://www.ldraw.org/documentation/ldraw-org-file-format-standards.html) which were ratified by the LDraw Standards Commitee. If you want to start from the beginning, you should probably read the specifications first and gather some experience from [the community forums](forums.ldraw.org) to get started.

Becoming famliar with "part authoring", the creation of parts, is just like playing an instrument: it is a matter of talent, time and effort.

If you want to drop me a note, please create an **issue** [here](https://github.com/nilsschmidt1337/ldparteditor/issues).


## Version 0.8.0

# 0. Getting Started
------

Make sure that you choose the right architecture for your OS and JVM (64bit or 32bit).
[Does my JVM support 64-bit?](https://github.com/nilsschmidt1337/ldparteditor/wiki/How-to-check-if-the-Java-Virtual-Machine-is-32--or-64-bit%3F)

1. Download the zip-Archive from [here](http://nilsschmidt1337.github.io/ldparteditor/).
I recommend to use the 64-bit version, if possible.
2. Extract the archive content to the location of your choice
      * On windows, double-click "run.bat" to start LPE.
      * On linux/mac, you have to excecute the shell script "run.sh" to start LPE.

![The application folder](https://lh3.googleusercontent.com/-yJv5KHi-XSg/VTOpKUFi98I/AAAAAAAAAcM/19H2nmuSwjk/w592-h364-no/FileListing.PNG)

Please note that this software is in the beta stage. Although, LPE 0.8.0 was carefully tested and developed, there are already known issues for this release. ***There is a potential risk of data loss.***

# 1. The Welcome Dialog
------

When you start LD Part Editor for the first time (or you reset the configuration), you will see the "Welcome Dialog". In this dialog you can specify the path of your **LDraw Library**, your **LDraw Parts Tracker Username** and your **Real Name**.

![Dialog on first start](https://lh5.googleusercontent.com/-oYhJ41yoEpA/VTOpK3TWg5I/AAAAAAAAAcM/gfdQrE7Gk_M/w423-h525-no/FirstStart.PNG)

> **Note:** If you want to contribute to the official LDraw library as a part author you have to agree to release the Work under the Creative Commons Attribution License version 2.0 ("the CCAL"). More info [here](http://www.ldraw.org/article/349.html).

Additionally, you can set your part authoring folder and the folder for the unofficial parts library. The benefits of using a seperate library for unofficial parts are quite self-explanatory: You can't mess up the official library content with LD Part Editor.

> **Note:** In the next release 0.8.1, the LDraw path and the unofficial path folder will be automagically filled if you had set the environment variable %LDRAWDIR% (Windows only)

When all paths are specified, you can hit the OK button. The program will load the primitives first and then it will parse the first line of each official library part. This will take some time and it is slower than parsing the *parts.lst* file, but it guarantees that you will the see the actual library content.

# 1. The Text Editor
------
![The Text Editor](https://lh4.googleusercontent.com/-OdoYjyVEbQY/VTOpWq3hAoI/AAAAAAAAAa0/LFhb3zOThxc/w593-h445-no/TextEditor.PNG)

The text editor let you edit the content of a DAT file.
> **Pro Tip:** You can drag and drop the tabs on other text editor windows and rearrange their order.

## Shortkeys:

Keys    | Action
--------|--------|
Alt+Shift+R | ![Sync Edit](https://lh4.googleusercontent.com/-KqqSCs2YJh8/VTO32HPyRbI/AAAAAAAAAcg/M-PLylvt6NA/w512-h88-no/SyncEdit.PNG) Edit vertex coordinates ("SyncEdit")
Esc | Cancel "SyncEdit"
Alt+F | Quick fix all issues in the selection
Ctrl+A | Select all
Alt+I | Inline selection
Alt+C | Round selection
Ctrl+Z | Undo
Ctrl+Y | Redo
Ctrl+S | Save

## Analysing Part Errors:

![Double Click on Error](https://lh6.googleusercontent.com/-4n7y4_L-jsg/VTO6BmJdeFI/AAAAAAAAAc4/_UoaM-XsLjc/w270-h164-no/Error1.PNG)

A double click on an item in the error list will highlight the line in the text editor.

![Context Menu On Error](https://lh6.googleusercontent.com/-f9_0h_ySgnw/VTO6BplCMmI/AAAAAAAAAc0/7MOjbx8d5dA/w345-h213-no/Error2.PNG)

With a right click, you can open the context menu and trigger a quick fix.


> **Note:** Not all errors and warnings can be fixed automatically. Some of them require human brainpower.


## Buttons:

Button  | Action
--------|--------|
![New Dat](https://lh5.googleusercontent.com/-28WgagaL8RU/VTO-V-T5N6I/AAAAAAAAAfo/xqc2TehzGy4/w25-h26-no/txtNewDat.PNG) | Creates a new DAT file
![OpenDat](https://lh6.googleusercontent.com/-HaUKAUomEw8/VTO-Wfr8FSI/AAAAAAAAAd8/hjKspdbLcGw/w28-h22-no/txtOpenDat.PNG) | Opens an existing DAT file
![Undo](https://lh5.googleusercontent.com/-Pik5tL3Mn4o/VTO-bd3aVpI/AAAAAAAAAfc/wb66KgZ2h60/w26-h23-no/txtUndo.PNG) | Undo (max. 100 steps)
![Undo](https://lh3.googleusercontent.com/-xiKupNpiHNQ/VTO-XFRjdsI/AAAAAAAAAfI/q-gw0WALxUk/w24-h25-no/txtRedo.PNG) | Redo
![Cut](https://lh5.googleusercontent.com/-Doel5iM8zE4/VTO-Ty2ucVI/AAAAAAAAAfo/rYGgkn6rG5k/w26-h23-no/txtCut.PNG) | Cut
![Copy](https://lh5.googleusercontent.com/-49T1YeSkWEA/VTO-TbbXWhI/AAAAAAAAAfo/C4e0wtMSVTs/w26-h23-no/txtCopy.PNG) | Copy
![Paste](https://lh3.googleusercontent.com/-PEj5EVRfvHY/VTO-W-2Hz7I/AAAAAAAAAeE/77nFuZcXrlw/w27-h24-no/txtPaste.PNG) | Paste
![Delete](https://lh4.googleusercontent.com/-1R9pAiYUC2o/VTO-UM2qXKI/AAAAAAAAAdc/AURzEA6Scsc/w26-h24-no/txtDelete.PNG) | Delete
![Toggle Error List](https://lh4.googleusercontent.com/-ZsdIxJVg59g/VTO-bJ1DaMI/AAAAAAAAAfA/vPgzDQD2su8/w25-h23-no/txtToggleError.PNG) | Toggles Part Error List

# 2. The 3D Editor
------
![The 3DEditor](https://lh4.googleusercontent.com/-ZI4O_bgHcHQ/VTOpY3lLUNI/AAAAAAAAAbU/8wtt5d-l7a4/w593-h445-no/3DEditor.PNG)