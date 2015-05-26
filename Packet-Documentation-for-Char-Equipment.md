**Packet Documentation.**

**Basics:**
Each major char packet has 4 different parts. Each of these parts is devoted to a separate character.
The order is this: ShastaFantastic, CheekyMonkey, monkeybrown, and then GruntMonkey.

**Backpack:**
_Coming soon..._

**Equipped gear and armor:**
The last 2, sometimes 3 lines of each section are for the char's currently equipped gear. You will see, if you view these lines with a HEX editor, that there are spaces of 8 blank bytes in-between each set of 8 "full" bytes. Each of these sets of bytes is the ID for each piece of gear. The order is this: Helmet, Shoulder/Back(aka armor), Shirt, and then Pants. The way you find the HEX ID for each piece of gear is simple: download this object list if you have not already: [Object List](https://www.dropbox.com/s/ckczcgiz9vp2a8u/objects.xml?dl=0). You then must find the object that you wish to equip. The first text on the line of each new object is the ID. You then convert this number into HEX. However, you are not done yet. You must switch the first set of 4 bytes with the last set of 4 bytes. **Example:** 12 34 becomes 34 12. You then add this number into the packet. 

**For further instructions see here:** [Packet Documentation on CDFalcon's LUNI wiki](http://luni-wiki.wikispaces.com/Packet+Documentation)

Written by CDFalcon.

_//NOTE: this is a "Plain English" text, a full, boring documentation is below(posted by pwjones, edited by CDFalcon). This is for the "basic minifigure" with no gear._

**Proper Documentation**
_//NOTE more coming soon_

[R:0x00,L:8] - ID

[R:0x08,L:4] - ...

[R:0x0c,L:142] - Name of character (wstring)

[R:0x9c,L:4] - Shirt color

[R:0xa0,L:4] - ...

[R:0xa4,L:4] - Pants color

[R:0xa8,L:4] - Hair style

[R:0xac,L:4] - Hair color

[R:0xb0,L:8] - ...

[R:0xb8,L:4] - Eyebrows

[R:0xbc,L:4] - Eyes

[R:0xc0,L:4] - Mouth

[R:0xc2,L:6] - ...

[R:0xc8,L:2] - Last World ID(last world visited)

[R:0xd2,L:4] - ... 23/24/25 4f 00 00

**//NOTE all above was written by pwjones. All below was written by CDFalcon.**

[R:0xd6,L:4] - Helmet

[R:0xda,L:4] - ...

[R:0xdd,L:4] - Neck/Shoulders

[R:0xe2,L:4] - ...

[R:0xe6,L:4] - Shirt(none default)

[R:0xea,L:4] - ...

[R:0xed,L:4] - Legs(none default)