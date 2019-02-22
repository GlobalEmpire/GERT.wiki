# GERTe External Relay Protocol.
### TCP Decentralized Relay Network

## Forewords
GERTe operates over TCP for maximum compatibility and stability.
A GEDS (Globally Engineered Data Server) server is a relay in the GERTe network.
A GEDS server is also known as a Peer.
A gateway is a GERTi to GERTe translation server, usually behind a strict NAT/Firewall.

GERTe uses binary encoded packets to minimize packet size (useful for high-latency connections) rather than string-based packets.

## Structures
Various structures are sent across the network. These include GERT addresses (both GERTi, GERTe, and GERTc,) IP addresses, ports (in pairs,) keys of 20 bytes length, data of length up to 255 bytes, and integers.

### GERTe Address
GERT addresses consist of 3 or 6 bytes depending on the usage. GERTe/i is 3 bytes while GERTc is 6 bytes. GEDS never parses GERTi addresses, however it will parse and enforce GERTe addresses.

### IP Address
IP addresses are four byte longs taken directly from the POSIX in_addr structure.

### Ports
Ports are always transmitted in pairs after an IP address. Each port is a two byte short resulting in a 4 byte structure.

### GERT Key
GERT Keys are 20 bytes long and only proceed a GERTe address. GERT Keys aren't processed beyond storage and comparison to the key database.

### Data String
Data strings are of variable length. Data length is determined by a preceding integer byte. As bytes are restricted to 255, so is the data string. Data strings are never parsed.

### Integers
Integers are passed only as single byte and as such are constrained to 255 at most. This includes length integers and command integers.

## Peer to Peer
Communication occurs between relays for purposes of routing data and maintaining a strong infrastructure. A file of authenticated peers is kept for purpose of protecting the network from fake peers who could damage the infrastructure.

Peers are specifically picked by the GERTe team with approval from the GERTi team.

### Commands
(0) (UN)REGISTERED  
(Broadcasted) Notifies relays that the gateway address has been claimed at this relay  
(2) ROUTE  
Routes data between two relays using minimal overhead (ROUTE and DATA are the same command integer and same structure with an extra GERTe address)  
(3) (UN)RESOLVE  
(Broadcasted) Notifies relays that a new address-key pair should be used. Relays shouldn't send this  
(5) (UN)LINK  
(Broadcasted) Notifies relays that a new peer is to be trusted. Relays shouldn't send this  
(7) CLOSEPEER  
Closes a connection between two relays gracefully  
(8) QUERY  
(Broadcasted) Requests all gateways to respond with either REGISTERED or UNREGISTERED for a given address

Commands are formed by integers transmitted at the start of every message. The opposite commands are the next integer.

### States
Peers do not contain state between each other as their communication is limited by gateway interaction.

### Errors
Peers only send errors when negotiating. They can send either the version error from the Gateway protocol or an additional (0,0,1) unauthorized error.

## Gateways
Communications between GERTi to GERTe servers and their associated relays.

### Commands
0. STATE
Used by relays to indicate result of a command to a gateway and by gateways to request the state.
1. REGISTER
Claims an address for this gateway using a key
2. DATA
Transmits data from a GERTi address to a GERTc address
4. CLOSE
Gracefully closes a connection to a relay

Commands are formed by integers transmitted at the start of every message.

### States
0. FAILURE
Initial gateway state. Should be changed upon negotiation. Also a response to failed commands with an error
1. CONNECTED
Gateway is connected to a relay, no other action has been taken
2. ASSIGNED
Gateway has successfully claimed an address. Used as a response to the REGISTER command.
3. CLOSED
Gateway has closed the connection. Used as a response to the CLOSE command.
4. SENT
Data has been successfully sent. Used as a response to the DATA command. This is not a guarantee for data that has to be sent to another peer, although it's unlikely to be incorrect.

### Errors
0. VERSION
Incompatible version during negotiation. Triple zeros (STATE, FAILURE, VERSION) is used in response
1. BAD_KEY
Key did not match that used for the requested address. Requested address may not exist
2. ALREADY_REGISTERED
Registration has already been performed successfully
3. NOT_REGISTERED
Gateway cannot send data before claiming an address
4. NO_ROUTE
Data failed to send because remote gateway could not be found
5. ADDRESS_TAKEN
Address request has already been claimed