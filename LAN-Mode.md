# LAN Mode

the server can be set into "LAN" mode (but unknown what that changes) by applying following hex patch:`

	C6 86 04 01 00 00 01 89 9E 08 01 00 00 C7 86 0C
	->
	C6 86 04 01 00 00 00 89 9E 08 01 00 00 C7 86 0C`