# UDP/Bitstream Networking Format

the traffic between game and server seems to be based on the Tribes networking model

[Starsiege TRIBES netcode paper](https://www.gamedevs.org/uploads/tribes-networking-model.pdf)

it also seem very close to the network implementation of 

[Torque Network Library](https://github.com/kocubinski/opentnl)

example:

[code in tnl to process a packet](https://github.com/kocubinski/opentnl/blob/master/tnl/netInterface.cpp#L425)

[similar code in BFP4F server executable](https://pastebin.com/h4GzNRpU)