The bluetooth protocol is entirely implemented over advertisements, and uses sequence numbers and UUIDs to implement a reliability layer. Extended Advertisements are required to fulfil the data requirements of these advertisements.

## Message Format
![Message-format](https://github.com/user-attachments/assets/110c7aaa-0638-4555-8f88-6beca45990dc).  
Vendor is currently 0xFFFF, the experimental vendor.  
Device Type is currently 0xDEAD.  
UUIDs are uniquely generated for each device.  
Session IDs are chosen at random when sending an initiate command and remain until the next initiate.  
Each time a new message is sent the sequence number is incremented, and overflows to 0 when it reaches USHRT_MAX.  
There exists a number of different commands, each with their own corresponding arguments.  

| Command       | Hex   | Arguments
| ------------- | ----- | -------------
| FC_WAITING    | 0x00  | Username
| FC_INITIATE   | 0x01  | Opponent UUID, Fighter ID, Move ID x4
| FC_ACCEPT     | 0x02  | Opponent UUID, Fighter ID, Move ID x4
| FC_MOVE_0     | 0x10  | None
| FC_MOVE_1     | 0x11  | None
| FC_MOVE_2     | 0x12  | None
| FC_MOVE_3     | 0x13  | None
| FC_FLEE       | 0xFF  | None
| FC_DONE       | 0xD0  | None

## Message Sequencing
With the exception of the Initiate Command, all commands occur at expected sequence points and it is known ahead of time which device will be sending the next packet. Message detection occurs by seeing a shift in the advertising packet.

Some typical sequences can be seen below:
![Message-Sequencing](https://github.com/user-attachments/assets/c58061d0-bd09-4c58-8731-4bce582f2b69)