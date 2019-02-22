# GERTe External Protocol API
### Official Global Empire Release

## Forewords
This document only describes the official API release. Third party APIs, whilst potentially reliable and useful, may not follow this document.

Versioning is defined by the format of x.y.z where x is major, y is minor, and z is patch.

The API will always maintain backwards compatibility between major versions (I.E. methods will never be removed until an increment of the major number.)
The API may add new methods between major and minor versions.
The API may change background behavior between major, minor, and patch versions.

## Requirements
The API is designed for the OpenComputers mod for Minecraft. Without this, emulation will be required.

This API depends on the OS, Component, Filesystem, and Internet libraries (specifically OpenOS versions.)

This API also depends on TCP functionality in the Internet library as well as the associated hardware. The card must be capable of reaching the general internet.

The API depends on the `peers.geds` file within the same directory. This file should be distributed with the API and may change. It is highly ill-advised to change this file manually for security and stability reasons.

## Returns
All methods either return `true` or `false` and an error if relevant, or in some cases, no return at all. When receiving data, the API may return nothing, or a table representing a packet.

## Startup
Initializing the API is incredibly simple. The API should be initialized for every program when it decides to use it (although it is potentially already initialized, the API will ensure it's safe to initialize.)

Startup is performed by calling `api.startup()`

## Registration
All gateways must register themselves with a valid GERTe address and key before sending data. The API does not track if it is registered nor what address it has registered, it instead relies on the relay it is connected to.

To register with an address call `api.register(addr, key)` where `addr` is a GERTe address and the associated 20 byte `key`

Possible errors include `BAD_KEY`, `ADDRESS_TAKEN` and `ALREADY_REGISTERED`. `BAD_KEY` means that the relay rejected the address key combination. `ALREADY_REGISTERED` means that the gateway is already registered with an address. `ADDRESS_TAKEN` means that the requested address is already registered by a different gateway.

## Transmission
The official API only allows transmissions from GERTi to GERTi via GERTe. This means that a GERTi address must be provided for each endpoint in a message.

To send data call `api.transmitTo(addr, from, data)` where `addr` is a GERTc address to send the data to, `from` is a GERTi address that the data is from, and `data` is the arbitrary data to send.

Possible errors include `NOT_REGISTERED` and `NO_ROUTE`. `NOT_REGISTERED` means the gateway has yet to register an address, see the previous section. `NO_ROUTE` means the relay failed to find a path to the requested target gateway (GERTe.) GERTe provides no mechanism to ensure the path to GERTi target was available.

## Reception
The official API only checks the connection for data when requested. This includes connection closures from the relay.

To receive data call `api.parse()`.

If the connection is closed, the API will call the error function instead of returning anything.

If data is not present, the method returns nothing. Otherwise it returns a table representing a packet. This table includes the `target` GERTi address, the `source` GERTc address, and the variable length arbitrary data.

## Shutdown
The official API prefers using a safe shutdown procedure, although the GEDS servers should be more than stable enough to survive any number of unclean shutdowns. Unlike the initialization method, the shutdown method does NOT ensure it is safe if the API environment is shared among programs (although it will avoid crashing.)

To shutdown the connection and cleanup most resources call `api.shutdown()`