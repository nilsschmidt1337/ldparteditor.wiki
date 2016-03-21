# LDPartEditor User Manual (Work In Progress)

***
This manual does not cover all [official LDraw specifications](http://www.ldraw.org/documentation/ldraw-org-file-format-standards.html) which were ratified by the LDraw Standards Commitee. If you want to start from the beginning, you should probably read the specifications first and gather some experience from [the community forums](http://forums.ldraw.org) to get started.

Becoming famliar with "part authoring", the creation of parts, is just like playing an instrument: it is a matter of talent, time and effort.

If you want to drop me a note, please create an **issue** [here](https://github.com/nilsschmidt1337/ldparteditor/issues) or [chat with me](http://bloochat.com/ldpartedit).


## Version 0.8.6

# Table of Contents
0. [Getting Started](https://github.com/nilsschmidt1337/ldparteditor/wiki#1-getting-started)
1. [The Welcome Dialog](https://github.com/nilsschmidt1337/ldparteditor/wiki#2-the-welcome-dialog)
2. [The Text Editor](https://github.com/nilsschmidt1337/ldparteditor/wiki#3-the-text-editor)
    * [Text Editor Shortkeys](https://github.com/nilsschmidt1337/ldparteditor/wiki#text-editor-shortkeys)
    * [Analysing Part Errors](https://github.com/nilsschmidt1337/ldparteditor/wiki#analysing-part-errors)
    * [Text Editor Buttons](https://github.com/nilsschmidt1337/ldparteditor/wiki#text-editor-buttons)
3. [Text Editor Features for the Advanced User](https://github.com/nilsschmidt1337/ldparteditor/wiki#text-editor-features-for-the-advanced-user)
4. [The 3D Editor](https://github.com/nilsschmidt1337/ldparteditor/wiki#4-the-3d-editor)
    * [Primitive Area](https://github.com/nilsschmidt1337/ldparteditor/wiki#primitive-area)
5. [3D Editor Features for the Advanced User](https://github.com/nilsschmidt1337/ldparteditor/wiki#3d-editor-features-for-the-advanced-user)
    * [Move a vertex on a line](https://github.com/nilsschmidt1337/ldparteditor/wiki#
move-a-vertex-on-a-line)

# 1. Getting Started
------

Make sure that you choose the right architecture for your OS and JVM (64bit or 32bit).
[Does my JVM support 64-bit?](https://github.com/nilsschmidt1337/ldparteditor/wiki/How-to-check-if-the-Java-Virtual-Machine-is-32--or-64-bit%3F)

1. Download the zip-Archive from [here](http://nilsschmidt1337.github.io/ldparteditor/).
I recommend to use the **64-bit** version, if possible.
2. Extract the archive content to the location of your choice
      * On windows, double-click "run.bat" to start LDPE.
      * On linux/mac, you have to excecute the shell script "run.sh" to start LDPE.

![The application folder](https://lh3.googleusercontent.com/-yJv5KHi-XSg/VTOpKUFi98I/AAAAAAAAAcM/19H2nmuSwjk/w592-h364-no/FileListing.PNG)

Please note that this software is in the beta stage. Although, LDPE 0.8.6 was carefully tested and developed, there are already known issues for this release. ***There is a potential risk of data loss.*** Please make a backup of all your part files you are working on.

[![Top](https://lh5.googleusercontent.com/-UNx5HtHVvYo/VTPVcBX0iQI/AAAAAAAAAgU/dvVKTTNLB-Q/w36-h26-no/top.png)](https://github.com/nilsschmidt1337/ldparteditor/wiki#table-of-contents)

# 2. The Welcome Dialog
------

When you start LDPartEditor for the first time (or you had reset the configuration), you will see the "Welcome Dialog". In this dialog you can specify the path of your **LDraw Library**, your **LDraw Parts Tracker Username** and your **Real Name**.

![Dialog on first start](https://lh5.googleusercontent.com/-oYhJ41yoEpA/VTOpK3TWg5I/AAAAAAAAAcM/gfdQrE7Gk_M/w423-h525-no/FirstStart.PNG)

> **Note:** If you want to contribute to the official LDraw library as a part author you have to agree to release the Work under the Creative Commons Attribution License version 2.0 ("the CCAL"). More info [here](http://www.ldraw.org/article/349.html).

Additionally, you can set your part authoring folder and the folder for the unofficial parts library. The benefits of using a seperate library for unofficial parts are quite self-explanatory: You can't mess up the official library content with LDPartEditor.

> **Note:** The LDraw path and the unofficial path folder will be automagically filled if you had set the environment variable %LDRAWDIR% (Windows only)

When all paths are specified, you can hit the OK button. The program will load the primitives first and then it will parse the first line of each official library part. This will take some time and it is slower than parsing the *parts.lst* file, but it guarantees that you will see the actual library content.

> **Pro Tip:** The application folder will contain a file named **config.gz** which stores your personal configuration. You can delete this file if you want to reset your settings. *This may be neccessary if the 3D view is broken.*

> **Information for beta testers:** The **error_log** file may contain useful debug information for me as the lead developer of LDPartEditor.

[![Top](https://lh5.googleusercontent.com/-UNx5HtHVvYo/VTPVcBX0iQI/AAAAAAAAAgU/dvVKTTNLB-Q/w36-h26-no/top.png)](https://github.com/nilsschmidt1337/ldparteditor/wiki#table-of-contents)

# 3. The Text Editor
------
![The Text Editor](https://lh4.googleusercontent.com/-OdoYjyVEbQY/VTOpWq3hAoI/AAAAAAAAAa0/LFhb3zOThxc/w593-h445-no/TextEditor.PNG)

The text editor let you edit the content of a *.dat file.
> **Pro Tip:** You can drag and drop the tabs on other text editor windows and rearrange their order.

[![Top](https://lh5.googleusercontent.com/-UNx5HtHVvYo/VTPVcBX0iQI/AAAAAAAAAgU/dvVKTTNLB-Q/w36-h26-no/top.png)](https://github.com/nilsschmidt1337/ldparteditor/wiki#table-of-contents)

## Text Editor Shortkeys:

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

[![Top](https://lh5.googleusercontent.com/-UNx5HtHVvYo/VTPVcBX0iQI/AAAAAAAAAgU/dvVKTTNLB-Q/w36-h26-no/top.png)](https://github.com/nilsschmidt1337/ldparteditor/wiki#table-of-contents)

## Analysing Part Errors:

![Double Click on Error](https://lh6.googleusercontent.com/-4n7y4_L-jsg/VTO6BmJdeFI/AAAAAAAAAc4/_UoaM-XsLjc/w270-h164-no/Error1.PNG)

A double click on an item in the error list will highlight the line in the text editor.

![Context Menu On Error](https://lh6.googleusercontent.com/-f9_0h_ySgnw/VTO6BplCMmI/AAAAAAAAAc0/7MOjbx8d5dA/w345-h213-no/Error2.PNG)

With a right click, you can open the context menu and trigger a quick fix.


> **Note:** Not all errors and warnings can be fixed automatically. Some of them require human brainpower.

[![Top](https://lh5.googleusercontent.com/-UNx5HtHVvYo/VTPVcBX0iQI/AAAAAAAAAgU/dvVKTTNLB-Q/w36-h26-no/top.png)](https://github.com/nilsschmidt1337/ldparteditor/wiki#table-of-contents)

## Text Editor Buttons:

Button  | Action
--------|--------|
![New Dat](https://lh5.googleusercontent.com/-28WgagaL8RU/VTO-V-T5N6I/AAAAAAAAAfo/xqc2TehzGy4/w25-h26-no/txtNewDat.PNG) | Creates a new *.dat file
![OpenDat](https://lh6.googleusercontent.com/-HaUKAUomEw8/VTO-Wfr8FSI/AAAAAAAAAd8/hjKspdbLcGw/w28-h22-no/txtOpenDat.PNG) | Opens an existing *.dat file
![Undo](https://lh5.googleusercontent.com/-Pik5tL3Mn4o/VTO-bd3aVpI/AAAAAAAAAfc/wb66KgZ2h60/w26-h23-no/txtUndo.PNG) | Undo (max. 100 steps)
![Undo](https://lh3.googleusercontent.com/-xiKupNpiHNQ/VTO-XFRjdsI/AAAAAAAAAfI/q-gw0WALxUk/w24-h25-no/txtRedo.PNG) | Redo
![Cut](https://lh5.googleusercontent.com/-Doel5iM8zE4/VTO-Ty2ucVI/AAAAAAAAAfo/rYGgkn6rG5k/w26-h23-no/txtCut.PNG) | Cut
![Copy](https://lh5.googleusercontent.com/-49T1YeSkWEA/VTO-TbbXWhI/AAAAAAAAAfo/C4e0wtMSVTs/w26-h23-no/txtCopy.PNG) | Copy
![Paste](https://lh3.googleusercontent.com/-PEj5EVRfvHY/VTO-W-2Hz7I/AAAAAAAAAeE/77nFuZcXrlw/w27-h24-no/txtPaste.PNG) | Paste
![Delete](https://lh4.googleusercontent.com/-1R9pAiYUC2o/VTO-UM2qXKI/AAAAAAAAAdc/AURzEA6Scsc/w26-h24-no/txtDelete.PNG) | Delete
![Toggle Error List](https://lh4.googleusercontent.com/-ZsdIxJVg59g/VTO-bJ1DaMI/AAAAAAAAAfA/vPgzDQD2su8/w25-h23-no/txtToggleError.PNG) | Toggles the part error list visibility.
![Find and Replace](https://lh6.googleusercontent.com/-XfiFA_H7GgI/VTO-Uu96duI/AAAAAAAAAdg/WYWoH2cHYgw/w26-h24-no/txtFindReplace.PNG) | Opens a standard search and replace dialog. The dialog uses the text editor tab which was last selected.
![Sort](https://lh4.googleusercontent.com/-fBbKepcmKIg/VTO-ZSJ9DrI/AAAAAAAAAeo/BVt5XslsvxM/w27-h25-no/txtSort.PNG) | Sorts the text editor content by a custom criteria. You can set the scope to **file** or **selection** and you can sort by... 1. ...**colour**, ascending. 2. ...**colour**, descending. 3. ...**type**, ascending. 4. ...**type**, descending. 5. ...**type and then colour**, ascending. 6. ...**type and then colour**, descending. **Pro Tip:** The sorting process will *not* change the BFC winding or !TEXMAP definitions.
![Split Quads](https://lh6.googleusercontent.com/-4PtSC5BKKUU/VTO-Z-X-a5I/AAAAAAAAAfY/Ex3A1Q3Ux9Q/w26-h24-no/txtSplitQuads.PNG) | Splits selected quad lines (type 4) into triangles (type 3)
![Unrectifier](https://lh4.googleusercontent.com/-QqKxWkFicOo/VTO-b5ppKTI/AAAAAAAAAfE/fv_3dc-J18Q/w28-h24-no/txtUnrectifier.PNG) | Splits all quad lines (type 4) into triangles (type 3) and inlines all *rect* primitives
![Duplicates](https://lh4.googleusercontent.com/-YRfHniYeEIU/VTO-Xdl8xqI/AAAAAAAAAeQ/MHCgkw51PW4/w27-h23-no/txtRemoveDuplicates.PNG) | Removes all duplicates and all invisible optional lines
![Inline](https://lh3.googleusercontent.com/-SUMRdwaJ0ek/VTO-U0jN-ZI/AAAAAAAAAfo/POUxfzGHcJA/w27-h24-no/txtInline.PNG) | Inlines the selection with partial BFC conformity
![Inline Deep](https://lh3.googleusercontent.com/-Aj6S9jFMDqg/VTO-VEW7hNI/AAAAAAAAAfo/9LwZmbQn_NA/w25-h24-no/txtInlineDeep.PNG) | Inlines the selection recursively with partial BFC conformity and no comments and whitespace ("Deep Inline")
![Inline Linked](https://lh4.googleusercontent.com/-yyTzhEZ3LI8/VTPKmQx8PHI/AAAAAAAAAf4/eyfw-y5nTaU/w28-h26-no/txtInlineLinked.PNG) | Inlines the selection "linked" so that the inlined file can be automatically exported with the **Subfile Compiler** (see *Features for the advanced user*)
![Compile Subfile Data](https://lh5.googleusercontent.com/-0-BOpkbUNm8/VTO-TYPSx4I/AAAAAAAAAfo/d8R6Z1F-q7M/w26-h23-no/txtCompileSubfiles.PNG) | Parses the file for *!LPE INLINE* meta commands and builds the subfiles automatically (see *Features for the advanced user*)
![Round](https://lh5.googleusercontent.com/-CMto-DsU4uI/VTO-YBguVzI/AAAAAAAAAeY/yJOhW0JGf2w/w26-h23-no/txtRound.PNG) | Rounds the selection. ![Rounding Settings](https://lh4.googleusercontent.com/-pmGNtswsu2c/VTOpRzl5QQI/AAAAAAAAAZk/ficH1p2uJG8/w218-h269-no/RoundCtrl.PNG) You can customise the rounding settings by pressing **Ctrl** and clicking on this button
![Toggle TEXMAP](https://lh5.googleusercontent.com/-jTPtfhQa4jc/VTO-aj9XqiI/AAAAAAAAAe4/f1QVv1Fboas/w28-h23-no/txtTexmap.PNG) | Toggles texmap geometry data meta command for the selected text **!:**
![Toggle Comment](https://lh3.googleusercontent.com/-P15-HXvqRLM/VTO-a28d-GI/AAAAAAAAAfU/FN5C7WKfs5s/w26-h25-no/txtComment.PNG) | Toggles the comment mask for the selected text
![Palette](https://lh3.googleusercontent.com/-EpCoGF9KW2k/VTO-WtUNwKI/AAAAAAAAAeI/xsOUBEzAwGs/w27-h24-no/txtPalette.PNG) | Opens a dialog for choosing a colour for the selected text. **Pro Tip:** You can customise the colour palette by pressing **Ctrl** and clicking on a colour button

[![Top](https://lh5.googleusercontent.com/-UNx5HtHVvYo/VTPVcBX0iQI/AAAAAAAAAgU/dvVKTTNLB-Q/w36-h26-no/top.png)](https://github.com/nilsschmidt1337/ldparteditor/wiki#table-of-contents)

## Text Editor Features for the Advanced User

###!LPE INLINE

A click on ![Compile Subfile Data](https://lh5.googleusercontent.com/-0-BOpkbUNm8/VTO-TYPSx4I/AAAAAAAAAfo/d8R6Z1F-q7M/w26-h23-no/txtCompileSubfiles.PNG) **Compile linked Subfile Data** parses the file for the special **!LPE INLINE** meta command.
All data between **!LPE INLINE** and **!LPE INLINE END** is parsed as subfile data.

*Syntax:*

```AutoIt
0 !LPE INLINE 1 [Colour Code] [Matrix] [Subfile Name]
0 !LPE INLINE END
```
**!LPE INLINE** can be *nested*.
```AutoIt
0 !LPE INLINE 1 [Colour Code1] [Matrix1] [Subfile Name1]
0 !LPE INLINE 1 [Colour Code2] [Matrix2] [Subfile Name2]
0 !LPE INLINE END
0 !LPE INLINE 1 [Colour Code3] [Matrix3] [Subfile Name3]
0 !LPE INLINE END
0 !LPE INLINE END
```

Take a look at this snippet:

```AutoIt
1 9 10 -4 10 1 0 0 0 -1 0 0 0 -1 myTestStud.dat
0 !LPE INLINE 1 14 0 -4 0 1 0 0 0 -1 0 0 0 -1 myTestStud.dat
0 Stud Tube Open without Outer Cylinder
0 Name: myTestStud.dat
0 Author: Magnus Forsberg [MagFors]
0 !LDRAW_ORG Unofficial_Primitive
0 !LICENSE Redistributable under CCAL version 2.0 : see CAreadme.txt

0 BFC CERTIFY CCW

1 7 0 0 0 2 0 0 0 -1 0 0 0 -2 4-4ring3.dat
0 BFC INVERTNEXT
1 14 0 -4 0 -6 0 0 0 4 0 0 0 -6 4-4cylc.dat
0 !LPE INLINE_END
```

After compiling this code, LDPartEditor creates a primitive file in your project location (inside the "P" folder), namely **myTestStud.dat**.
Colour 14 will be replaced by colour 16. The content is also multiplied by the inverse of the original transformation matrix.

[![Top](https://lh5.googleusercontent.com/-UNx5HtHVvYo/VTPVcBX0iQI/AAAAAAAAAgU/dvVKTTNLB-Q/w36-h26-no/top.png)](https://github.com/nilsschmidt1337/ldparteditor/wiki#table-of-contents)

### !LPE CSG - Contructive Solid Geometry (CSG)

LDPartEditor has build-in CSG features. You can use CSG bodies by defining them with the text editor.
I recommend to use basic LDraw primitives first (like *box.dat* and *8-8sphe.dat*), so you can edit them in the 3D editor and transform them into a CSG model later on.

The general workflow will proceed as follows:

1. Create basic shapes with the **!LPE CSG_{Geom} ...** meta command (of course *{Geom}* needs to be replaced by a valid shape)
2. Modify the shapes with the set operations  **!LPE CSG_UNION**, **!LPE CSG_DIFFERENCE**, **!LPE CSG_INTERSECTION**
3. Compile the result with **!LPE CSG_COMPILE ...**
4. Modify the shapes until your work is finished
5. Inline the **!LPE CSG_COMPILE** meta command to generate the triangles
6. Eliminate all T-junctions manually

Now we will create a model like this:

![CSG Shape](https://lh6.googleusercontent.com/qrjXXNRN4mUcWoO19FiuyCwS1zp9rA4WyEjTdbjqF2I=w458-h370-no)

```AutoIt
0 // CSG commands can be used in subfiles, too
0 // The identifiers are non-global and bound to the file / subfile

0 // It is possible to inline CSG commands from subfiles

0 BFC CERTIFY CCW

0 // Set the quality and epsilon value (optional)
0 // SYNTAX 0 !LPE CSG_QUALITY [3 to 48]
0 !LPE CSG_QUALITY 24
0 // SYNTAX 0 !LPE CSG_EPSILON [>=.0001]
0 !LPE CSG_EPSILON .0001

0 // Define the shapes
0 // SYNTAX 0 !LPE [CSG SHAPE] [ID (can be any string without spaces)] [COLOUR] [MATRIX]
0 !LPE CSG_CUBOID    a  4 0 0 0 1 0 0 0 1 0 0 0 1
0 !LPE CSG_ELLIPSOID b  1 0 0 0 1.35 0 0 0 1.35 0 0 0 1.35

0 !LPE CSG_CYLINDER  c  2 0 -1 0 .7 0 0 0 2 0 0 0 .7
0 !LPE CSG_CYLINDER  d  2 -1 0 0 0 2 0 .7 0 0 0 0 .7
0 !LPE CSG_CYLINDER  e  2 0 0 -1 .7 0 0 0 0 .7 0 2 0

0 // Modify the shapes
0 // SYNTAX 0 !LPE [CSG FUNCTION] [origin ID] [origin ID2] [target ID3]

0 !LPE CSG_UNION c d d
0 !LPE CSG_UNION d e d
0 !LPE CSG_INTERSECTION a b f
0 !LPE CSG_DIFFERENCE f d f

0 // Compile the output
0 // SYNTAX 0 !LPE CSG_COMPILE [ID]
0 // The COMPILE command displays the CSG volume on the screen
0 // Inlining the following line will generate triangles of the CSG volume
0 !LPE CSG_COMPILE f

0 // E.g. 
0 // Inlined: !LPE CSG_COMPILE f
3 4 -10 1.5752766 7.3133416 -10 1.5752766 8.313231 -10 3.3930404 7.6749177
3 4 -10 1.5752766 7.3133416 -10 -2.6084895 6.481139 -10 -2.6084895 7.9504156
3 4 -10 1.5752766 7.3133416 -10 -2.6084895 7.9504156 -10 9.094947E-16 8.866396
...
```

> **Note:** Change **0 !LPE CSG_COMPILE _f_** to **0 !LPE CSG_COMPILE _d_** and see what happens. Do you understand why it displays three green cylinders?

CSG supports the following shapes 
- [x] CSG_CIRCLE
- [x] CSG_CONE
- [x] CSG_CUBOID
- [x] CSG_CYLINDER
- [x] CSG_ELLIPSOID
- [x] CSG_QUAD

[![Top](https://lh5.googleusercontent.com/-UNx5HtHVvYo/VTPVcBX0iQI/AAAAAAAAAgU/dvVKTTNLB-Q/w36-h26-no/top.png)](https://github.com/nilsschmidt1337/ldparteditor/wiki#table-of-contents)

# 4. The 3D Editor
------
![The 3DEditor](https://lh4.googleusercontent.com/-ZI4O_bgHcHQ/VTOpY3lLUNI/AAAAAAAAAbU/8wtt5d-l7a4/w593-h445-no/3DEditor.PNG)

## Primitive Area

It is possible to change the zoom and the rotation of the primitive area. You can zoom with **Ctrl+Scroll Wheel** and you can rotate the view by pressing the **Middle Mouse Button** and moving the mouse.

You can scroll with the **Scroll Wheel**, or with **Page Up**/**Page Down** or by pressing the **Right Mouse Button** and moving the mouse.

![Primitive Area](https://lh3.googleusercontent.com/-XYs8rk5JN00/VTOpPhPbB5I/AAAAAAAAAcI/L7A5QpMuTF4/w286-h478-no/Primitives.png)

> **Pro Tip:** You can edit the contents of **primitive\_rules.txt** to create custom categories.

To insert a primitive into your model, you have to drag and drop it from the primitve area into a 3D view.

![DragNDropPrimitives](https://lh4.googleusercontent.com/-XoMWaUVGpPc/VUerLyuoSGI/AAAAAAAAAiM/oe9s40xK_x8/w728-h685-no/DragNDropPrimitives.PNG)

You can extend a closed primitive category ![Closed Category](https://lh5.googleusercontent.com/-bs6TBGig64c/VUetTBlUL8I/AAAAAAAAAik/g_RefnwQJnM/w74-h68-no/PrimitiveCategory.PNG) by double-clicking on it. The extended category will be look like this

![Extended Category](https://lh4.googleusercontent.com/-wnZkQpREnAk/VUetTFKBamI/AAAAAAAAAig/NkqmqFtVrPo/w278-h69-no/PrimitiveCategoryExtended.PNG)

Of course, you can collapse an opened category by double-clicking on it again.

[![Top](https://lh5.googleusercontent.com/-UNx5HtHVvYo/VTPVcBX0iQI/AAAAAAAAAgU/dvVKTTNLB-Q/w36-h26-no/top.png)](https://github.com/nilsschmidt1337/ldparteditor/wiki#table-of-contents)

## 3D Editor Features for the Advanced User

###Move a vertex on a line

You can move a single vertex on a defined line between two vertices.
Create the following snippet:
```AutoIt
0 // "Move on Line" Tutorial

2 24 0 0 0 4 6 0
0 !LPE VERTEX 4 4 0
```
It should look like this:

![A line and a vertex](https://lh3.googleusercontent.com/-aTENZrOAs24vtG6uBrAL9FE6PqvJFMGiJ2t38nbXekTEEhnhe_CqHJY_tSGMyzGf4WM4IbzrR-7HuIu4jo_Y6_p6scyzdFvNaVHSl2dm3cb1Zh-du-QIJGfUHC50ifEnpqadteJKzO5zvBaKAxJNVezcXGPw_1iQ0kO_5Itvxs-JSTGjAO4RiMDc-NEoStE-ncZrWFze-Kk2ylbYnYq6lBdWxI5bMoTpDXF3RdyJLEZQGW6egVvRqo_eD0cagESgHv3LDrKZLg1SSwB5WiWbk1Uqh22eMxYMhOQkoWlniTu3eeh44iRvN_bZl7rchQBxBhqzwQjKfIB_luGjliOZWFkR_epYMDCWz0cLlPSFzgNRS9yuXEg15S2G3PlZG2FTwlhq9l6IAyt7V-yEPHP24r2dnF-DNhUYqxSJRudf-JOT4RluO2JCXWDo0pGyRUle0mrIQTKQX8faP9GRdzFPf5LQIqXhglcq-q47a7uBbj31WJsC7FwUMrp_lfDMHkIeTb0F_1zJWPcY0xXkg_nDBFwn-jVSPYzK9CB0D-56a3vX2pN--Q2S2p7CfH8iT9KInt1=w509-h340-no)

Now select the two vertices from the line:

![Two selected vertices](https://lh3.googleusercontent.com/eZrcIcAkrgf-TC9ChwYSf0Z8RmvRAGhATQvvnuRYNVfhUiMLazHcY3E6lL7NGVUnBncEOKblUzP6kv9eeruVMkBb6uWAKi1WEOvJodGL1ysEeC3vbnt0XsgVDiNXwNxL1khsv2Fs-1jEKqPKKcdb5OG4Wxfgy1v9qvSURk4RRaiuwK-a7nwt_mNaTli0yv0BoUGRBRIhibjibZ88tER1bfbI0fUSp1ekFgBogvLyJVpNUkd28nC7SK3uCcgxPICZdheOJB5XQRnX4I8QqUdFNpJIoEbY5NCANsI7XxDrdXD-4JDOKFTYJ-0GdX6THZL2dlfnUAMFjNb-oor9BgYZC4t_jmnAbLMQYzv9JX8FW_AuQb8HmIJ2eS2_G4CqDSve2AbmdMFxmOHdBPkdR_ZDb3SrOwinFo4TubHNd1gaRB5AhAtEJzQ02yBquMjvmXgqV3KyLvOXYUfTQAQOr_-MsYQ2TuhspZ_9Kqn0ny1E9WXDjOXixHlsH8v1GW3oYTV0_yd_DeUtWBdnpXfLAbXV7ApoyG-hj7P3iNO4rA1DxywJjWFfYYz5SyC1PG61PC-ZoL9F=w511-h342-no)

Click on the "Move on Line" button from the 3D editor (![Move on Line](https://lh3.googleusercontent.com/Mpc-PHTd0d-jqwLNNRfj8Ozs0lG0qtsm7h0nkCq6-1nGfXe8BG8DrSrEd3loh1NDE2zZZ1CgXAOXB4RjxlHnvpsY4dnOcUhf31HqnWYAEvjfKpfTqMMl8W8Wz32clDHkIoDQOVmBq5-mJcbKN55_SzCta95pDeSpxU81xQF_WRCuLmr722lJl-au_sE6UvX3NQ8o_GdrnJoxHfug782Wnr8EqdsCT8A8HLdygdb3QkwJ2CrE7H7XbPsfgxl0TeYZ2N5EW3xi63G-8VQldG3AwCyHREvjlARLmEx8HDsJpFM-CUjTidIZ9uXRyvobMMzTuG7KkiSeQ4Xwh5rrCrOO7iXc8wBxvNlurlGJZusx3fgYcnc_qzCVptNSvEUZTaxlH925VbhHFv4z5fdwqqYMNh7USHdwkiFJk-_RpqD0fhiyhOPv7Amfd5z8Snp5bx224c6enN8r6MakjbwiZFvLkacTGrv07XM10Y4F2I1ZYvfFjwIp-ljcfWCfcZshrobXSaS7W0lt11eLsJv7lT7dyR39tBu8HY3ImGYDd5nx5NvmUkA-tCDQL5UhlO6hZgUWmfgw=w47-h35-no)).

Select the vertex which should be "moved" on this line.

![The target vertex is selected](https://lh3.googleusercontent.com/_Ysrt2JxVBHvufiCMtAUpkLBAh-bpfLf8YUNf9g5OL75rKL721RNR-CFGwxxA5vM95otF1Dfxn7Pn6Ucqhu54tTJaez6ladfANd2crOv2OhSwTF0Xo_yxsz8S-v-_pPW9hcpUoQlWrloPhW0J8Qc0towyY7DIre1elw9mvVcv1-bOzPl_GYPomYtoyYcamN2LzGn3NKaDs_MlfddwGM9Ws8w4UMoUJuPd2xoBu-0xHKV-_8TxitEDq_bh9uikANNiejGYZUxg7Pcqjg47jCCRepEJmWYjauggXpUC4LNVlNrpglq7eUppwtmJWra55h2ZkKPrnWQfvdiyUXX9rEfy8uxTakVf-VJWTUJ8mDlU7w4F0tRaqJEYJWDZjthsFI4SE5Co43N32MEeh1jL3DDxF50sVWoup0EvHB1CdYgWWdMCxKeyEo5f8z5zvKEduU8Z7yO80Opbm0d60uZX0XTbZRykSVgTLJrzLOZgc8SHDh-pCwCZv2NTbhVYTJgyH7ocGPJ39dCSV1ZPE577ZfeG_aETU9h2AGfgRXSu9sc1ElXgmeZVhvNzPZpJpcnaljgG7SM=w513-h339-no)

Finally, click on "Merge/Split"->"Set X/Y/Z (for Selection)" 

![X and Z are not checked](https://lh3.googleusercontent.com/J9kr3SqYPIPTI0ayLaM27dc3Md6IZwZz-Sls9jzZSGLOXvWly1nysAtp9g6VNwDXAwN0UK4RBjMjlTAu93v_ZdEEUbgjTnd8BysgusRHvOk7NSCnyHOV7gqCmDDZy53vEk2J8oJ0RB0kPgn_BbxoXbFnxJ1Z9PI9r3i8S7JYx-3Dg_zJ3oxZ3oagyO40HdI-dAXPCmdXZv7YeC0KDl_FofNV2EW6McZcqaC8imY-q9JgYfv5LkLf751yrEkEgURGCEuYwj_lVRa-o_09l05dC_9O3VybRR8Gi8an1lr5jfs0Qfrg3uyeMLfoQxgwAvNGTwJefKvmo5pPi3gCylIA1j9VGdLRcfrU2G_jZp67KamEHCuOGUvR7rU-pioqbFHQfdE3rEpgPOaqbbQlTDf5ODhTFvvvnQKKodB4gIX9jGTrQ-KfBxiVtQ8FRnbaRFQbUn8dYJGC6a2PWgXfnUmQ-w-escpR2uwjAKaIZGX7itkKNa1WNuGdP2qJFvKu6Uypn-JdryKHkE31rwy97-QhQqS-K1iN5IlpsFGXGeWjnIOy7DX2w2r3tMIBQEvw5Abi4kHL=w218-h226-no)

Uncheck the X-axis and the Z-axis and click "OK".

![The vertex is now on 2.667|4|0](https://lh3.googleusercontent.com/CJeDS74vbOhXk3q75LQw743zax7MynpiKl4WvqC6XUz4Ear9vAt5tzd4WQH8Yx9mH8zcuRvg7HCFSik9KcoXY3GOIKl0t1MRUO_Xb2Fri5gyHwuBnY-EBYsM49ivVzQ5QvQrJ13Zx6gsEWbRgTJfKI44R9gO8bB4woGq_vqQuLOkgdeq-lDx0VSSTqz9aJ57Qq2cjB7sTXbxBcycOpFVkbDRDeRJ82KKjK-Kr-NNvxAcff-_wSfGMeXn7W78ZZquFZ17qurlZqDduCREiaTeNpR2CRe6CZ4DAqfy2IdEUV94biYVRhu3yXOlBiDsoXKSYOnwQ7RKsjkq1dqJh4j_9Vyk_lS_nWa8Suj9HAyJlKTSjENXVa-6H7qxvyiu9__KtOcE1_-9yla_cTLdbwZGUfECHYVnyzTLPBmLqT_VyB6yYhNYNwEdPmj1Bdilu4GRa4xxy1-eRAIJNo47Gr7uUVyw3DJTqs-iy0gh75TkB8QA1Eu8zODFECYKh5y1fzUxc7EXrLj32K8qQyweJz9YQJ1MGfpbLk_O9pS7hA32WUjnv8vJUNUAVD7PlXM4ssrRfD0o=w510-h339-no)

The vertex is now moved to a point (2.667|4|0) on this line where Y is 4.

*Synopsis*: LDPE can calculate the vertext position on the line between two choosen vertices.

1. Select two vertices
2. Hit the "ML" botton
3. Select one vertex
4. Click on "Merge/Split"->"Set X/Y/Z (for Selection)" 
5. Uncheck **two** axes and click OK.

[![Top](https://lh5.googleusercontent.com/-UNx5HtHVvYo/VTPVcBX0iQI/AAAAAAAAAgU/dvVKTTNLB-Q/w36-h26-no/top.png)](https://github.com/nilsschmidt1337/ldparteditor/wiki#table-of-contents)