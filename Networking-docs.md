This page is a list of the packet formats and structures used for communicating between a client with a compatible mod and a server with DeltaLogger.

### Client Status Packet

Class: `CheckClientStatusPacket`

Identifier: `deltalogger:check_client_status`

When a player joins, an empty packet is sent to the client. On the DeltaLogger official client, a packet is sent back to the server with the following format, which the server uses to send a log message.

ID: `0`, content `boolean`

### Search packet

Class: `SearchPacket`

#### Client to server

Takes a String, like the search command has a String. The client is required to send a single string with the `WHERE` statement of the SQL query

#### Server to client

This packet is still being worked on, more info to follow
