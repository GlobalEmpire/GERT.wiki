This is a section on how to enable your programs and server to use GERT. A video will be linked once I produce one, but the text documentation will be complete, and the video is technically unnecessary. Direct links to the necessary files are found at the end.

# A. _How to Enable your Programs to Use GERT_

Creating or modifying a program to use GERT is quite simple. You will need to do the following:
  1. At the beginning of your program, call `local GERTi = require("GERTiClient")`
This will make the GERTiClient library available to you, and will attempt to connect the computer to a GERTi network, if it is not already connected. There must be GERTiClient.lua in the computer's /lib folder.

  2. Determine the GERT address of any other computers you wish to connect to. Unless the network administrator edits them, GERT addresses are static, so you can have your program save them in a configuration file after the first time running.

  3. Call `GERTi.openSocket(address, doEvent, connectionID)`. This method takes three arguments; the first is a GERTi or GERT address. Using a full GERT address is required if you wish to have your computer connect to another one on a different MC server, or an IRL computer connected to the GERTe network. The second is a boolean (true or false) that determines whether you want events pushed when the socket receives a data packet, with the format of "GERTData", connection origin, connection destination, connection ID. The data itself is **NOT** sent through the event. Connection ID is a number you may provide, which assigns a connection a specific number to distinguish between multiple sets of applications connecting between the same pair of computers. If doEvent is omitted, connectionID must also be omitted.

doEvent and connectionID are optional parameters and may be omitted.

  4. Call `socket:write(data)` and/or `socket:read()`. Once a socket is opened, read/write operations may be performed on it. Socket:write(data) will accept any data that is under 8000 bytes in length, and can be transmitted over a network. Tables and functions must be stored in a different format (e.g. serialized) before passing to socket:write(). Socket:read() returns a table of data packets received since the last call. The table has numeric indices from 1-20, depending on how many data packets have been received. 

Your program is now ready to use on the GERT network!

# B. _How to Set up a GERT Network on Your Server_

### Setting up a GERTi network
For GERTi to function properly, you must have at least 3 computers with wired/wireless/linked network cards. One computer will be the Master Network Controller (MNC) and must have GERTiMNC.lua in a folder where it may be executed (e.g. /usr/bin). For optimal performance and stability, we recommend that GERTiMNC.lua be run on startup, which may be accomplished by an autorun.lua script.

For all other computers you desire to connect to GERT, they must have GERTiClient.lua in their /lib folders. Computers that will be directly running programs using GERT need not perform any additional steps. To expand the network and ensure that all clients can be reached, we recommend that all computers be fitted with GERTiClient.lua, and use an autorun.lua script that calls `local GERTi = require("GERTiClient")`. This will ensure that as many computers as possible are connected to the GERT network.

If you just want to link computers between your server, you are now done! If you want to connect your server to GERTe and enable communications outside of Minecraft, you must follow the steps below.

### Connecting to GERTe

1. Contact MajGenRelativity to obtain a GERTe address and key. You may open an issue on this repository asking for one, or you may go to https://discord.gg/f7VYMfJ and ask there.
2. The MNC computer must have an internet card.
3. The MNC must have GERTeAPI.lua in /lib, and it must have peers.geds in the same folder as GERTiMNC.lua
4. The MNC must have GERTconfig.cfg in the same folder as GERTiMNC.lua, and the file should have two lines. One line must have the GERTe address, which is formatted like xxxx.yyyy, and the second line must have your GERTe key. Please do not tell others your key, as that allows them to access the GERT network as you.

Now your network is fully set up, and you may enjoy using all the programs that support GERT!

GERTiClient.lua: https://github.com/GlobalEmpire/GERT/blob/master/GERTi/GERTiClient.lua
GERTiMNC.lua: https://github.com/GlobalEmpire/GERT/blob/master/GERTi/GERTiMNC.lua
GERTeAPI.lua: https://github.com/GlobalEmpire/GERT/blob/master/GERTe/GERTeAPI.lua
(peers.geds coming soon)