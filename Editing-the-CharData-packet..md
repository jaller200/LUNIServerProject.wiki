**New and improved tutorial!**
In order to change your gear to play as a new char ingame, you must use the Unstable-Dev version of LUNI 6.1 found on this GitHub

**Setting up the server:**

1: Open WorldLoop.ccp, and the MySQL database in XAMPP. In the database, navigate to the characters section of the LUNI database, and copy on the character’s IDs(you must have created a char with 6.1 before this)

2: In WorldLoop.ccp, navigate to line 335 and change 63450 to the ID you just copied. Save the file and rebuild the solution. 

3: Now go to Debug\world and change the names of “world_2adecompress.bin” and “world_2adecompress.bin.bak” to “world_2a.bin” and “world_2a.bin.bak”, respectively. And yes, you can replace the current files…

**Editing world_2a.bin**

4: Now it is time to edit world_2a.bin to change the gear of your char. We have created a character for you to use for the time being. It is a character wearing Color-Variant Assembly Armor. He also is a mythran(you can change this by changing your GMLevel to 0x01)

5: In order to change your gear, you first must use Control-F(the find command, Command-F on a Mac) to find the equipped gear. I have placed the ID of the gear here for your convince:
Head: 12962,
Neck and Back(armor): 12963 ,
Chest: 12947,
Legs: 12949

6: Replace these items with ones of your choice. You can find all items you need here, at this object list:
https://www.dropbox.com/s/ckczcgiz9vp2a8u/objects.xml?dl=0

7: Change "CharName" to your player's name. It is on the second line.

8: Save the file, and have fun!

**Written by CDFalcon for public use**