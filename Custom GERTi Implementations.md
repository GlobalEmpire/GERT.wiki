## I. Introduction
GERTi, is a networking protocol for OpenComputers that provides networking services across wired cards, wireless cards, and linked cards. 
While the complete GERT protocol allows for communication across the Internet, GERTi is only for communication within a Minecraft Server/World. 
This document explains the working of the backend and API offered on OpenOS, to help Operating System developers provide their own version of GERTi. 
A certain level of backend implementation is mandatory, but offering an identical API to the official OpenOS version is only recommended. This means that support 
for connections, paths, and message handling is required, but offering sockets is not required.

## II. Compatibility.
All implementations of GERTi will be interoperable and fully compatible, due to implementation of the same backend. GERTi can be made fully
compatible with GERTe by installing the GERTeAPI on the GERTiMNC.

## III. Technical Terminology
Terms found in the Terms section at https://github.com/GlobalEmpire/GERT/wiki/GERTi will not be re-listed here, with the exception of API.

**API**: The GERTi API is the forward facing API that programmers developing programs for GERTi will call. An in-depth feature discussion is in
Section 5, but it provides functionality such as sockets, determining a computer's address, and more. Although not recommended, this may vary across
OS implementations of GERTi

**Backend**: The GERTi backend is the collection of functions and event handlers that are responsible for handling everything from data transmission, to
network node management. The backend is not designed to be accessible to programmers utilizing GERTi, and must support the same functionality across GERTi
implementations.

**Connection**: A GERT connection only exists at the two endpoints of the connection. A connection is defined by its beginning, ending, connection ID, order
variable, and any stored data.

**Modem**: From this point on, a modem is assumed to include wired cards, wireless cards, and linked cards unless specified otherwise.

**Neighbor**: A neighbor is a node that is directly reachable from a specified node. That is, a regular modem.send will work for transmitting a message.

**Official Implementation**: The official implementation is the OpenOS implementation of GERT found in the Global Empire GERT GitHub repository.

**Path**: A GERTi path exists between two connection endpoints and is just a table entry specifying the next node a packet associated with a given pair of computers
needs to move to. A path is defined by its origination, destination, the modem address of the next computer to send a message to, and the port needed.
While there may be multiple connections between any given two computers, they will only have one path, as it sits below the connection layer.

**Tier**: The tier of a node is a measure of how many hops it will take to get to a MNC. Tiers lower than 3 can not exist, which means any node is at most seven
hops away from each other.

## IV. GERTi Client Backend
### A. Stored data
   1. The Neighbor Table
			A node must keep a record of the next node on the path to the MNC. A table of neighbors is recommended to improve performance and reduce potential network
			bottlenecking. The official implementation utilizes a table indexed by a neighbor's GERTi address, with fields for the modem address, port, and tier. The 
			port field is used as a means of quickly keeping track of whether the neighbor is using either a linked card, or a wired/wireless card.
    
   2. The Connection Table
		  A node must support at least one open connection. If only one connection at a time is supported, a simple data structure can be used, and the node can be
		  configured to refuse any further connection attempts. If the implementation supports more than one connection, a table structure may be used to store
		  connections. The official implementation uses a set of subtables indexed by destination, origin, and then connection ID. The data and order variables are
		  stored as further subtables in a connection.
    
   3. The Path Table
		  The path table is used to store paths. A node must support multiple paths to allow for proper network functionality. The official implementation organizes
		  paths in a table with indexes of origination and then destination. Each path stores the modem address of the next hop, and the port used to connect to that
		  modem.
    
   4. The Data Table
		  It is not required for an implementation to internally store data, but it is strongly recommended, as this will allow for buffering data, re- 
		  ordering, and good socket support. The official implementation stores the data table inside of a connection table entry, but this is not mandatory.
		
###  B. Connectivity Support
  
   Any GERTi implementation must support connecting over wired, wireless, and linked cards. This will allow for a user to install GERTi without worrying about 
   what network interface they need to use. The official implementation provides this support by checking for and then registering a wired/wireless and/or linked 
   card. If a network card is detected, it checks for wireless connectivity and automatically tries to set an appropriate signal strength. The "transInfo" 
   function checks the port of an outgoing data request, and then determines the appropriate interface. Linked card traffic can always be distinguished due to the 
   port always being 0.
   
###  C. GERTi Message Flags
   
   1. Definition
   
		GERTi Message Flags are modem messages sent by GERTi nodes at various points during their lifetimes that are used to trigger responses in other nodes. GERTi 
		Message Flags can be checked for by reading the first "data" parameter of any modem_message event, that is the first parameter after the packet 
		identification parameters. An implementation must support the full suite of message flags.
		
   2. CloseConnection
   
		This flag is used to indicate when a connection should be closed. The proper behavior is to close the connection if it ends in this node, or to forward on 
		the message to the next hop in the path
		
   3. Data
   
		This flag is used to indicate an incoming data packet. This flag is further discussed in Section F, "Data Handling."
		
   4. NewNode
   
		This flag is used to indicate a new node joining the network, but before it has received a GERTi address. A node must respond by transmitting its GERTi
		address and tier. Storing the neighbor at this time is not recommended as the new node does not have a GERTi address or tier yet.
		
   5. OpenRoute
   
		This flag is fired whenever a connection is being opened from another GERTi node. This flag is further discussed in Section E, "Connection Opening."
		
   6. RemoveNeighbor
   
		This flag is fired whenever another node is attempting to disconnect from the network. This should be handled by deleting the node from the neighbor table 
		if it is a neighbor. Whether it is a neighbor or not, the RemoveNeighbor flag should be transmitted to the highest tier neighbor this node posseses, so 
		that the MNC can update its master records.
		
   7. RegisterNode
   
		This flag is used to indicate that another node is attempting to acquire a GERTi address. This flag should be transmitted to the highest tier neighbor this
		node posseses, and it should await a "RegisterComplete" flag. Once the "RegisterComplete" flag is received, it should be retransmitted back to where the
		"RegisterNode" flag came from. This will allow a new node to receive its GERTi address.
		
   8. RETURNSTART
   
		This flag represents the final part of the startup phase for a GERTi node. At this point, a new node contacts all of its neighbors and informs them of its
		GERTi address and tier. It is at this point that a neighbor should be entered into the neighbor table.
		
   9. Receiving Packets
   
		This is not a flag. However, a simple packet reception function can be set up to receive a modem_message event or equivalent, and then check for a GERTi 
		Message Flag. A table of flag handlers can be stored and then called based on the flag set in the message. While having this exact setup is not necessary,
		it is how it is done in the official implementation.
		
###  D. Startup and Shutdown
   
   1. Definition
		GERTi uses a 3 phase startup procedure and 2 phase shutdown shutdown procedure. This allows for graceful adjustment of the network. The startup and 
		shutdown procedures must be followed in their entirety, as it is important in allowing for proper network flexibility.
		
   2. Startup
	
   3. Shutdown
   
###  E. Connection Opening
   
###  F. Data Handling
	
## V. GERTi API
(Coming Soon)

## VI. GERTiMNC Functionality
###  A. Differences from GERTi Client
  1. The GERTiMNC utilizes more complex data structures than a GERTiClient to allow for storing every node in the network, and keeping track of their heirarchical
		relationships. 
	2. It includes file I/O capability to allow for storing GERTi addresses. 
	3. It has no API.
	4. It integrates optional GERTe functionality.
	
###  B. (Coming Soon)
  
Revision 1.1 Draft 3 created on February 22, 2019