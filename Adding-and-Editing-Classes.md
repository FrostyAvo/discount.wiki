# Editing existing classes

Each class has its own .class file in data/classes. They can be edited using the inspector in the dev tools.

![A red arrow pointing at the inspector button in the Source 2 dev tools window.](https://i.imgur.com/PdwxUgC.png)

You can also find the class files through the asset browser and click on them to open them in the inspector.

![The Source 2 dev tool asset browser showing files with the .class extension. ".class" has been written into the search bar.](https://i.imgur.com/avJL0YS.png)

In the inspector you can modify the parameters of the class that you selected. Any changes you make will show up in-game when you save the file and respawn as the class.

The weapon names need to match the .weapon file names in data/weapons.

![The Source 2 dev tool inspector showing the parameters of the Engineer class.](https://i.imgur.com/D1YwnGx.png)

# Adding new classes

To add a new class, you have to create a new .class file and add it to the class selection screen.

To create a class file, open a new file in the inspector and click on "class" in the Type menu.

![A red arrow pointing at the "class" option in the Type menu of the Source 2 dev tool inspector.](https://i.imgur.com/xFtOtGv.png)

This will create a class template that you can fill in as you wish.

![The Source 2 dev tool inspector displaying a blank template for a new class asset.](https://i.imgur.com/qOLChts.png)

Once you're finished, save the class file.

![A Windows 10 save prompt saving a file called "myclass.class". The folder has other .class files in it. The folder path is data/classes from the addon's folder.](https://i.imgur.com/VKQ6y4o.png)

To add your class to the class selection screen, you have to add its file name without the .class extension to the AllClasses array in ClassData.cs.

![A red arrow pointing at the text string "myclass" in an open code file in Visual Studio 2019. The file's name is ClassData.cs and the string is in a static array called AllClasses.](https://i.imgur.com/dsoQs4S.png)

Now your new class will automatically appear in the class selection screen and you can select it.

![A class selection screen from the S&box gamemode "Discount Team Shooter". The player has selected the class called "Myclass".](https://i.imgur.com/Cq8VBHI.png)