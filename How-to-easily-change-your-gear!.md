This is a tutorial on how to change gear for LUNI 0.6+ **Originally discovered by joni a.k.a Jonny**

1. Start the XAMPP control panel (If you don't have it you can download it here: https://www.apachefriends.org/download.html) 

2. Once the control panel is up click start beside both Apache and MySQL. (If you encounter any errors visit the "How to start/setup the server" page on this wiki) then click Admin beside MySQL it should take you to a page called PHPMyAdmin you should be able to spot the "luni" tab. Click it and then characters.

3. Download the objects file from https://www.dropbox.com/s/ckczcgiz9vp2a8u/objects.xml?dl=0

4. Open it in Notepad or Notepad++

5. Search for the piece of gear you'd like with Ctrl+F

6. Copy the id of the gear you want

7. Paste it in the corresponding area in the characters section of your luni MySQL database(you must make a character first!) 
EXAMPLE: If I wanted a large jetpack the id is 3735 I would then enter the id under "neckID" beside the character of my choice