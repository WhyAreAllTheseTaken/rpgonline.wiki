This is a tutorial on how to install RPGOnline for the Eclipse IDE. This tutorial assumes you already have "Eclipse IDE for Java Developers" installed.

## Downloading

1. Navigate to https://github.com/Tomaso2468/rpgonline/releases and download the rpgonline.zip file for the latest stable release. 
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(170).png]]
2. Save this to a directory where you store libraries.
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(171).png]]
3. Extract the zip file. 
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(172).png]]
4. You should be left with a folder containing .jar files, .dll files, .so files, .dylib files and .txt files. 
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(173).png]]

## Adding the library to eclipse
1. Go to Window->Preferences in the top bar 
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(175).png]]
2. Make a search for "Libraries" in the search box, click on "User Libraries" and then press "New". 
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(176).png]]
3. Enter the name "RPGOnline" into the name box.
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(177).png]]
4. Once the library is created press "Add External Jars".
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(178).png]]
5. Navigate to the folder you extracted the library into.
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(180).png]]
6. Select all jar files in this folder and add them to the library (Press CTRL+A to make this easier).
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(181).png]]
7. Navigate to the lwjgl.jar file and expand it if it is not expanded.
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(182).png]]
8. Select Native Library Location and then press "Edit".
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(184).png]]
9. Select "External Folder"
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(185).png]]
10. Navigate and select the extracted rpgonline folder.
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(186).png]]
11. Press "OK"
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(187).png]]
12. Press "Apply and Close"
[[https://github.com/Tomaso2468/rpgonline/blob/master/wiki/install_eclipse/Screenshot%20(188).png]]

That is all that is needed. To add RPGOnline to your project simply add it the same way as any other library in eclipse.