### I. Introduction
GERTi, is a networking protocol for OpenComputers that provides networking services across wired cards, wireless cards, and linked cards. 
While the complete GERT protocol allows for communication across the Internet, GERTi is only for communication within a Minecraft Server/World. 
This document explains the working of the backend and API offered on OpenOS, to help Operating System developers provide their own version of GERTi. 
A certain level of backend implementation is mandatory, but offering an identical API to the official OpenOS version is only recommended. This means that support 
for connections, paths, and message handling is required, but offering sockets is not required.

### II. Compatibility.
All implementations of GERTi will be interoperable and fully compatible, due to implementation of the same backend. GERTi can be made fully
compatible with GERTe by installing the GERTeAPI on the GERTiMNC.

### III. Technical Terminology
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

**Tier**: The tier of a node is a measure of how many hops it will take to get to a MNC. Tiers higher than 3 can not exist, which means any node is at most seven
hops away from each other.

### IV. GERTi Client Backend
  A. Stored data
  	1. The Neighbor Table
		A node must keep a record of the next node on the path to the MNC. A table of neighbors is recommended to improve performance and reduce potential network
		bottlenecking. The official implementation utilizes a table indexed by a neighbor's GERTi address, with fields for the modem address, port, and tier. The 
		port field is used as a means of quickly keeping track of whether the neighbor is using either a linked card, or a wired/wireless card.
	2. The Connection Table
		A node must support at least one open connection. If only one connection at a time is supported, a simple data structure can be used, and the node can be
		configured to refuse any further connection attempts. If the implementation supports more than one connection, a table structure may be used to store
		connections. The official implementation uses a set of subtables indexed by destination, origin, and then connection ID. The data and order variables are
		stored as further subtables in a connection.
	
### V. GERTi API
(Coming Soon)

### VI. GERTiMNC Functionality
  A. Differences from GERTi Client
  	1. The GERTiMNC utilizes more complex data structures than a GERTiClient to allow for storing every node in the network, and keeping track of their heirarchical
		relationships. 
	2. It includes file I/O capability to allow for storing GERTi addresses. 
	3. It has no API.
	4. It integrates optional GERTe functionality.
  B. (Coming Soon)
Revision 1.1 Draft 2 created on February 17, 2019