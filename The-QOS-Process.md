# The QOS Process

QOS ([quality of service](https://en.wikipedia.org/wiki/Quality_of_service)) is the process that the game aswell as the server use to determine their connection to the internet and with that their NAT type. If the server cant reach the QOS Server he will instantly close its gameport. Most of the log-breakpoints in the interesting lbp section are about this process. As its called from within the main windows msg loop, it is called regulary until the internal statemachine is finished.

* [The Mainloop](https://pastebin.com/z1H9dCwF)
* [The Eventhandler](https://pastebin.com/H5pqsdbk)

As the official QOS server for P4F are offline, I used the QOS server of another active game, this should be emulated too at some point.

[from ProviderInfo.cs](https://github.com/zeroKilo/BFP4FToolsWV/blob/master/BFP4FLauncherWV/Info/ProviderInfo.cs)
`

        public static string QOS_IP   = "gossjcprod-qos01.ea.com";
        public static int    QOS_Port = 17502;
        public static string QOS_Name = "ea-sjc-prod";
        public static string QOS_SName = "sjc";`

other possibilities
`

	qos-prod-bio-dub-common-common.gos.ea.com
	17504
	bio-ams-prod-bfh
	ams
	
	qos-prod-bio-sjc-common-common.gos.ea.com
	17504
	bio-sjc-prod
	sjc`

# Order of calls

[Here a log of the html requests and responses](https://pastebin.com/s5BZmAqE)

The order of urls that get called is:
1. /qos/qos?vers=1&qtyp=1&prpt=18567
2. /qos/qos?vers=1&qtyp=2&prpt=18567
3. /qos/firewall?vers=1&nint=2
4. /qos/firetype?vers=1&rqid=XXX&rqsc=XXXX&inip=XXXXXXXX&inpt=18567

The Process starts by requesting settings from the QOS Server via http/tcp. Between those request UDP traffic (10 packets) is sent and received to measure up and download speed

![](https://i.imgur.com/ZvWl4ki.png)

In the 4th step there is UDP send again, but this time the HTML-OK from the previous request waits until all UDP packets where received and responded to (or timeout)

![](https://i.imgur.com/BGFPwJh.png)

The game executable aswell as the server do this all the same way, just it seems the timeout for the server is set too short, so it cant finish this process in time. To bypass this problem you only need to patch the timeout check away (make the "if" on line 191 in mainloop to always jump)

here a bytepattern to achieve this with a hexeditor:
`

	7E 2F 8B C2 83 88 28 01 00 00 20 8B 03 C7 80 28
	->
	EB 2F 8B C2 83 88 28 01 00 00 20 8B 03 C7 80 28`

now the server will find out its NAT type aswell its up/download speed (UBPS and DBPS in blaze fields)

