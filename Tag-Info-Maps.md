# Tag Info Maps

The game executable use a different way to store the structures for blaze requests and responses, it uses Tag Info Maps.
Every Blaze RPC class ends with a function that returns a point to a TagInfoMap structure:

![](https://i.imgur.com/f37eZqc.png)

In IDA those look like this

![](https://i.imgur.com/R3xOLgT.png)

Decoded this now looks like this:`

	00 EE EB 86  0E 0C 09 01 00 00 00 00             //0x86ebee = "ANON"
	00 A3 3C 87  04 10 E4 00 61 93 F3 00 41 00 00 00 //0x873ca3 = "ASRC"
	00 33 99 8E  01 08 2C 00                         //0x8e9933 = "CIDS"
	00 EE E9 8E  04 10 18 01 61 93 F3 00 41 00 00 00 //0x8ee9ee = "CNGN"
	00 A6 FB 8E  0A 0C 48 00 00 00 00 00             //0x8efba6 = "CONF"
	00 F4 EC A6  04 10 20 00 61 93 F3 00 01 01 00 00 //0xa6ecf4 = "INST"
	00 B2 9B B6  0E 0C 08 01 00 00 00 00             //0xb69bb2 = "MINR"
	00 F0 1C BA  04 10 D8 00 61 93 F3 00 21 00 00 00 //0xba1cf0 = "NASP"
	00 24 9B C2  04 10 FC 00 61 93 F3 00 41 00 00 00 //0xc29b24 = "PILD"
	00 74 C8 C2  04 10 14 00 61 93 F3 00 01 01 00 00 //0xc2c874 = "PLAT"
	00 67 48 C3  04 10 0C 01 61 93 F3 00 41 00 00 00 //0xc34867 = "PTAG"
	00 F3 FC C6  0A 0C 78 00 00 00 00 00             //0xc6fcf3 = "QOSS"
	00 A3 3C CB  04 10 F0 00 61 93 F3 00 41 00 00 00 //0xcb3ca3 = "RSRC"
	00 72 69 CF  04 00 08 00 61 93 F3 00 01 01 00 00 //0xcf6972 = "SVER"`

where the first 4 bytes are the tag bytes, then one type byte and one byte offset to the next entry, the other values are unknown. But with the internal Blaze logs these are only needed for packets that are not send at all. The 4 Tag label bytes are a special 6 bit encoding used in Blaze, see [Blaze.cs](https://github.com/zeroKilo/BFP4FToolsWV/blob/master/BlazeLibWV/Blaze.cs) line 355

to find a tagmap for a specific RPC command, search for the class string, the vmt will contain a function that returns it and that vmt will have the getTagInfoMap function as last entry

![](https://i.imgur.com/Sz5n1oB.png)