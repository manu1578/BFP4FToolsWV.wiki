# General Game Information

* The game was produced by [Easy Studios](http://battlefield.wikia.com/wiki/Easy_Studios)
* The game uses the [Refractor 2 Engine](http://battlefield.wikia.com/wiki/Refractor_2)
* Its the first game to use the BlazeSDK
* It uses [DirtySDKEAWebKit](https://github.com/xebecnan/EAWebkit/tree/master/EAWebKitSupportPackages/DirtySDKEAWebKit) in particular protossl of it for SSL
* Because it uses the same engine, it shares alot of its codebase with other games
* You can find the 2142 logo and plenty of references to it in the server executable
* The game was active from 2010 - 2015
* With the [Battle Field Bad Company 2 Server leak](https://www.unknowncheats.me/forum/battlefield-bad-company-2-a/64053-bfbc2-server-files-leak.html), the [BF2 ded Linux Server leak](https://www.unknowncheats.me/forum/battlefield-2-a/249024-bf2-ded-server-source-debug-infos.html) and the [BF3 ded Server PDB leak](https://www.unknowncheats.me/forum/battlefield-3-a/71032-bf3-pdb-836535-a.html) there are also debug information available that can be used for compare reversing
* Only the 2015er game executable uses [ASLR](https://en.wikipedia.org/wiki/Address_space_layout_randomization), which can be deactivated with a flag or [tool](https://github.com/zeroKilo/ALSRemover), so offsets in IDA match in debuggers
* Game content can be edited with [BF2 Editor](https://www.moddb.com/games/battlefield-2/downloads/battlefield-2-editor-v13)