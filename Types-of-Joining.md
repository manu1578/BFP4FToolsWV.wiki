`

	//joinByBookmark 
	//[0004:0067] Game Manager Component:getFullGameData
	GetFullGameDataRequest = {
		GIDL = [
		]
		PIDL = [
		[0] = "test-server"
		]
	}
	
	//joinByMatchmaking 
	//[0004:000D] Game Manager Component:startMatchmaking
	StartMatchmakingRequest = {
		ATTR = [
		]
		BTPL = 0/0/0
		CRIT = {
		CUST = {
		}
		DNF = {
			DNF = 101 (0x0000000000000065)
		}
		GEO = {
			THLD = ""
		}
		NAT = {
			THLD = ""
		}
		PSR = {
			THLD = "requireDecay"
		}
		RANK = {
			THLD = "requireExactMatch"
			VALU = RANKED (2) (0x00000002)
		}
		RLST = [
			[0] = {
			NAME = "serverGravityRule"
			THLD = "matchAny"
			VALU = [
				[0] = "yes"
			]
			}
		]
		RSZR = {
			PCAP = 65535 (0xFFFF)
			PMIN = 0 (0x0000)
		}
		SIZE = {
			ISSG = 0 (0x00)
			PCAP = 32 (0x0020)
			PCNT = 25 (0x0019)
			PMIN = 1 (0x0001)
			THLD = "matchAny"
		}
		SKLZ = [
		]
		TEAM = {
			PCAP = 0 (0x0000)
			PCNT = 0 (0x0000)
			PMIN = 0 (0x0000)
			SDIF = 0 (0x0000)
			THLD = ""
			TID = 65534 (0xFFFE)
			TLST = [
			]
		}
		UED = [
		]
		VIAB = {
			THLD = ""
		}
		}
		DUR = 30000 (0x00007530)
		ECRI = [
		]
		GNAM = ""
		GSET = 1031 (0x00000407)
		GVER = "0.01.217848.3"
		IGNO = false
		MODE = 1 (0x00000001)
		NTOP = CLIENT_SERVER_PEER_HOSTED (0) (0x00000000)
		PATT = [
		]
		PLST = [
		]
		PMAX = 0 (0x0000)
		PNET (union : 2) = {
		VALU = {
			EXIP = {
			IP = 
			PORT = 3659 (0x0E4B)
			}
			INIP = {
			IP = 
			PORT = 3659 (0x0E4B)
			}
		}
		}
		QCAP = 0 (0x0000)
		SIDL = [
		]
		VOIP = VOIP_DISABLED (0) (0x00000000)
	}
	PingResponse = {
		STIM = 1529349602 (0x5B2805E2)
	}
	
	//joinByPlayerName 
	//[0004:0009] Game Manager Component:joinGame
	JoinGameRequest = {
		ATTR = [
		]
		BTPL = 0/0/0
		GID = 0 (0x00000000)
		GVER = "0.01.217848.3"
		JMET = JOIN_BY_PLAYER (8) (0x00000008)
		PNET (union : 2) = {
		VALU = {
			EXIP = {
			IP = 1341744986 (0x4FF9675A)
			PORT = 3659 (0x0E4B)
			}
			INIP = {
			IP = 3232281136 (0xC0A8B230)
			PORT = 3659 (0x0E4B)
			}
		}
		}
		SLID = 255 (0xFF)
		SLOT = SLOT_PUBLIC (0) (0x00000000)
		TIDX = 65535 (0xFFFF)
		USER = {
		AID = 0 (0x0000000000000000)
		ALOC = 0 (0x00000000)
		EXBB = {
		}
		EXID = 0 (0x0000000000000000)
		ID = 0 (0x0000000000000000)
		NAME = "test-server"
		}
	}`