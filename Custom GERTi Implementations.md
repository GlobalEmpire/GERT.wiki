### 1. Introduction
GERTi, is a networking protocol for OpenComputers that provides networking services across wired cards, wireless cards, and linked cards. 
While the complete GERT protocol allows for communication across the Internet, GERTi is only for communication within a Minecraft Server/World. 
This document explains the working of the backend and API offered on OpenOS, to help Operating System developers provide their own version of GERTi. 
Full backend implementation is mandatory, but offering an identical API to the official OpenOS version is only recommended. This means that support 
for connections, paths, and message handling is required, but offering sockets is not required.

### 2. Compatibility.
All implementations of GERTi will be interoperable and fully compatible, due to implementation of the same backend. GERTi can be made fully
compatible with GERTe by installing the GERTeAPI on the GERTiMNC.

### 3. Technical Terminology
Terms found in the Terms section at https://github.com/GlobalEmpire/GERT/wiki/GERTi will not be re-listed here, with the exception of API.

**API**: The GERTi API is the forward facing API that programmers developing programs for GERTi will call. An in-depth feature discussion is in
Section 4, but it provides functionality such as sockets, determining a computer's address, and more. Although not recommended, this may vary across
OS implementations of GERTi

**Backend**: 

### 4. GERTi API
### 5. GERTi Backend (out of date)
  A. Premise
    GERTi provides a simple, distributed and powerful network for OC computers inside of a minecraft server. GERTi handles the networking
    of OC computers to each other, and when enabled by an appropriate protocol (e.g. GERTe) can connect to computers outside of a
    minecraft server.
    
  B. Implementation overview
    Upon startup, a GERTi enabled computer will use all available communication channels to attempt to reach a gateway through up to 2
    intermediate computers. This currently allows for around 16 million clients on any GERTi network.
    
  C. Implementation details
    Startup:
    1. Upon startup, a GERTi enabled computer checks for tunnel cards and wired/wireless network cards.
    2. If it has a linked card, attempt to check for a GERTi computer on the other end by transmitting "AddNeighbor".
    3. If it has a wired/wireless card, do a broadcast on port 4378 with the message "AddNeighbor" to look for GERTi enabled computers.
    4. Listen for "RETURNSTART" from neighboring computers.
    5. Set this computer's tier to that of the lowest GERTi channel number's tier plus 1.
    6. Engage listener so that other computers that send out broadcasts can connect through this computer.
      6a. On startup message reception, reply with computer Tier number, network card UUID, if this computer is tier 0/1/2.
    7. Forward local database connections up through chain to gateway.
    
    Communication
    1. Upon inter-server communication requests from within the computer, attempt to connect to gateway, either directly, or through the
    highest ranked parent node.
      1a. If gateway acknowledges connection, forward data through it, and out of the network.
      1b. If gateway does not respond, report an error.
    2. Upon inter-server communication request from a child node, follow step 1.
    3. Upon infra-server communication request from within the computer, attempt to lookup target network card UUID in local database.
      3a. If UUID is found, transmit directly, skip rest of 3.
      3b. If UUID is not found, request parent node to look up UUID in its local database.
      3c. If parent does not respond, report error.
    4. Upon infra-server communication request from a child node, attempt to lookup target network card UUID in local database.
      4a. If UUID is found, attempt to open connection to network card, and notify child of success.
      4b. If UUID is not found, request parent node to look up UUID in its local database.
      4c. If parent does not respond, report error.
   D. GERTi Gateway operation
    Startup:
    1. Register event listener to listen for new clients.
    2. Attempt to connect to external routing protocol (GERTe preferred, but not necessary)
    3. Collect and organize routing table and paths to every child node.
    
    Communication:
    1. Upon infra-server communication request from a child node, look up most efficient (fewest hops) path to requested node.
      1a. If path found and verified, route communication to destination
      1b. If no paths found, report error.
    2. Upon inter-server communication request from a child node, prepare Ocranet cell for transmission to external routing protocol.
	2a. If external protocol not available, send FAIL cell.
Revision 1.1 Draft 1 created on February 17, 2019