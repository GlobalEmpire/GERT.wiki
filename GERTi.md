GERTi (Globally Engineered Routing Technology internal) handles passing messages between computers in a network, and for integration into other networks. GERTi networks connect to other GERTi networks and other GERTe services through a GERTe Gateway which bridges a GERTi network to the GERTe network. Additional documentation will be added below to explain various methods, and a tutorial on how to use GERTi.

# Terms:
**GERTc address**: Globally Engineered Routing Technology complete: This is the designation for a GERTi network connected to the GERTe internetwork through the GERTiMNC. A GERTc address is a universally unique address specifying a particular GERTi computer on a GERTe endpoint. 0000.1999:0123.0456 would mean GERTi client 0123.0456 on the GERTe endpoint 0000.1999

**GERTiAPI**: The GERTiClient.lua file found in this repository.

**GERTi MNC**: The Master Network Controller. Only one can exist per network, and it controls all the clients, converts address, and can participate in connection pathfinding. Also links the GERTi network to the GERTe network if GERTe functionality is enabled.

**GERTi Node**: Each computer running GERTiClient.lua

**Connection ID** Connection ID's are functionally equivalent to OC modem ports, or TCP ports. They are named Connection ID's and not ports to avoid confusion with standard OC modem ports.

&nbsp;


# The GERTi API:
For programs and users to interact with GERTi (and GERTe), they will need to use the GERTiClient API in their programs. To do so, merely include GERTiClient.lua in your /lib folder, require the API, and it will automatically load and try to join a network. Documentation of each public function in the API follows:

&nbsp;

GERTi.**getAddress**(): string

This returns the GERTi address of the client. It will be in the format of xxxx.yyyy, with leading 0's deleted. Examples include: 0.1 and 105.4091. Addresses start at 0.1 and increment up to 4095.4095, which allows for over 16 million clients connected to a single GERTi network.

&nbsp;

GERTi.**getConnections**():table

This returns a table of all currently open connections on the computer, whether it is the origination or destination. Connections are subtabled based on destination and origin address, with each entry being a comma delineated list of connection ID's open between the two computers. An example would be:

    local myTable = GERTi.getConnections()
    local connectionList1 = myTable[0.1][0.2]

This will get a list of all open connections originating from the     computer with an address of 0.2, and with a destination of the computer with an address of 0.1.

&nbsp;

GERTi.**getNeighbors**(): table

This returns a table of neighboring GERTi Clients that can be directly contacted. The table is indexed by the GERTi address of each computer, with the subfields being "add" for the modem address, "port" for the port used to connect to that computer (useful for telling whether it is a modem or tunnel connection), and "tier" being the tier of the computer, ranging from 1 to 3 inclusive for other clients. A lower number indicates that it is logically closer to the MNC.

    local myTable = GERTi.getNeighbors()
    local node1 = myTable[0.1]
    print("Node modem address is "..node1["add"]..", the port is "..node1["port"]..", and the tier is "..node1["tier"])

&nbsp;

GERTi.**openSocket**(): socket object
This is the main function used with GERTi to open a socket to another computer to read and write data. Further details on how to manage a socket afterwards is covered in the separate guide on how to use GERT in your program. OpenSocket takes 3 arguments. 
1. The GERT address of the destination. This may either be a GERTc address (e.g. 1865.1731:0.1) or a GERTi address (e.g. 1.105). Note: Using a GERTi address limits the destination to being on the same network as the origination.
2. DoEvent. This is either true, false, or not included if a connectionID will also not be specified. If set to true, GERTi will push an event with ID "GERTData" to allow for event driven programming.
3. ConnectionID. May optionally be specified to ensure that 2 clients will be able to find a connection to each other.

