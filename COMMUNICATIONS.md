# REQUIRES UPDATING

# Communications
## IP Scheme

|         Device                |        Description          |           Default IP Address   |
|:----------------------------:|:----------------------------:|:----------------------------:|
| RoverRouter1                 |  Onboard Router              |  LAN: 10.0.0.1 |
| ControlModule1               |  ControlModule1              |  10.0.0.128 |
| ControlModule2               |  ControlModule2              | 10.0.0.110 |
| RosMaster                    |                              | 10.0.0.111 |

## Message Specification
[message.xml](https://github.com/dgitz/eROS/blob/release/src/Communication/MessageGeneration/message.xml)

### SPI Messages
There are currently 2 types of SPI messages: Query and Command.

#### SPI:Query
_Master Output_

| Byte Index | Byte Value | Description |
|:----------:|:----------:|:--------------------------------:|
| 0 | 0xAB | Start Delimiter |
| 1 | Packet Type | Type of Packet (enum). |
| 2-15 | 0 | Push out zero's so Slave can push data out.

_Slave Output_

| Byte Index | Byte Value | Description |
|:----------:|:----------:|:--------------------------------:|
| 0 | 'a' | Acknowledge byte.  Used to sync up master. |
| 1-12 | Packet Data | Packet Data. |
| 13 | Checksum | XOR Checksum |

#### SPI:Command
Not Currently Supported
