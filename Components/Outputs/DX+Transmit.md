## DX+ Transmit
## Settings

- Port
    - DXNet Port Number
    - Default, Auto-assigned
___
## Phoenix API
___
### Description

Publishes processed data to DX+ streams.

### I/O

Receives numeric vector data for publishing.

Produces data packets for DX+ streams.

### JSON Setup Keys

This component follows standard input keys:

- sourcename
- streamid

Component specific global keys:

- listen_address
    - Description: The network address for the DXNet Transmit server to listen on
    - Type: string
    - Default: "*"
- port
    - Description: The control port for the DXNet Transmit server to listen on
    - Type: integer
    - Default: -1
- protocol
    - Description: The transport protocol for the server to listen on
    - Type: string
    - Default: tcp
- announce
    - Description: Whether to enable mDNS service discovery (`_dxnet._tcp.local`) for the server
    - Type: boolean
    - Default: true
- password
    - Description: Optional authentication password for connected DXNet Receivers
    - Type: string
    - Default: ""
- hwm
    - Description: Outbound queue high-water mark for the server
    - Type: integer
    - Default: 1000000
