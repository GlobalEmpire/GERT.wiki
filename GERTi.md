GERTi (Globally Engineered Routing Technology internal) handles passing messages between computers in a network, and for integration into other networks. GERTi networks connect to other GERTi networks and other GERTe services through a GERTe Gateway which bridges a GERTi network to the GERTe network. Additional documentation will be added below to explain various methods, and a tutorial on how to use GERTi.

Terms:
**GERTe**: Globally Engineered Routing Technology external: Handles connections between Minecraft servers and the real world.

**GERTiAPI**: The GERTiClient.lua file found in this repository.

**GERTi MNC**: The Master Network Controller. Only one can exist per network, and it controls all the clients, converts address, and can participate in connection pathfinding. Also links the GERTi network to the GERTe network if GERTe functionality is enabled.

**GERTi Node**: Each computer running GERTiClient.lua

The GERTi API:
For programs and users to interact with GERTi (and GERTe), they will need to use the GERTiClient API in their programs. To do so, merely require the API, and it will automatically load and try to join a network. Documentation of each public function in the API follows:

GERTi.**getAddress**(): string
This returns the GERTi address of the client. It will be in the format of xxxx.yyyy, with leading 0's deleted. Examples include: 0.1 and 105.4091. Addresses start at 0.1 and increment up to 4095.4095, which allows for over 16 million clients connected to a single GERTi network.

GERTi.**getNeighbors**(): table
This returns a table, which is an ordered and numbered list (also known as a sequence) of neighboring computers. Every entry has a numeric index starting at 1, and has a subtable with the keys of "address", "port", and "tier", which store the neighbors modem (not GERT) address, its port, and its tier. The port will always be 4378, unless the neighbor is connected over a link card, in which case it will be 0.

GERTi.**getPaths**(): table
This returns a table, which is an ordered and numbered list of all paths. Paths are routes between GERTi nodes to transfer data. Every entry has a numeric index starting at 1, and has a subtable with the keys of "destination", "origination", "nextHop", and "port". Destination and origination specify the beginning and ending modem addresses of the clients connected via this path. NextHop contains the modem address of the next client in the path to pass data to. Port contains the port number of the next client, which will always be 4378 or 0.

