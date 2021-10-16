# Editing existing weapons

Each weapon has its own .weapon file in data/weapons. They can be edited using the inspector in the dev tools.

![A red arrow pointing at the inspector button in the Source 2 dev tools window.](https://i.imgur.com/PdwxUgC.png)

You can also find the weapon files through the asset browser and click on them to open them in the inspector.

![The Source 2 dev tool asset browser showing files with the .weapon extension. ".weapon" has been written into the search bar.](https://i.imgur.com/R3WLODl.png)

In the inspector you can modify the parameters of the weapon that you selected. Any changes you make will immediately show up in-game when you save the file.

![The Source 2 dev tool inspector showing the parameters of a shotgun weapon.](https://i.imgur.com/YiSEur0.png)

# Where are the building tools?

The building tools are special hardcoded weapons that are given to any class with the "Buildings" special ability in their class file. To edit them, you have to edit their respective code files in code/weapons.

# Adding new weapons

To add a new weapon, you have to create a new .weapon file and assign it to a class so they can use it.

To create a weapon file, open a new file in the inspector and click on "weapon" in the Type menu.

![A red arrow pointing at the "weapon" option in the Type menu of the Source 2 dev tool inspector.](https://i.imgur.com/NOusxpY.png)

This will create a weapon template that you can fill in as you wish.

![The Source 2 dev tool inspector displaying a blank template for a new weapon asset.](https://i.imgur.com/CS8ynpH.png)

Once you're finished, save the weapon file. Remember the name that you give to the file, you'll need it to assign the weapon to a class.

![A Windows 10 save prompt saving a file called "myweapon.weapon". The folder has other .weapon files in it. The folder path is data/weapons from the addon's folder.](https://i.imgur.com/qvbDyRf.png)

To assign the weapon to a class, you have to open that class' .class file, which is also edited in the inspector.

![The Source 2 dev tool asset browser showing files with the .class extension. ".class" has been written into the search bar.](https://i.imgur.com/avJL0YS.png)

Change one of the weapon attributes of the class to the name you gave to the weapon file earlier, without the .weapon extension.

![A red arrow pointing at the text field "Primary Weapon" in the Source 2 dev tool inspector. "myweapon" has been written into the field. The open file is called "engineer.class".](https://i.imgur.com/Xg2ZRwt.png)

Now when you select that class in-game, they should have that weapon in the weapon slot you assigned it to.