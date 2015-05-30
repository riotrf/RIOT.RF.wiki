The Link Layer has only one packet format used for both advertising channel packets and data channel packets. Every BLE packet therefore always consists of four fields:

1. Preamble
2. Access Address
3. PDU
4. CRC

#### Preamble
The advertising channel packet preamble is: **0xAA** (10101010)

The data channel packet preamble is either: **0xAA** (10101010) or **0x55** (01010101) depending on the LSB of the Access Address.

If the LSB of the Access Address is 1, the preamble shall be: **0x55**

If the LSB of the Access Address is 0, the preamble shall be: **0xAA**

#### Access Address
The Access Address for all advertising channel packets is: **0x8E89BED6** (10001110100010011011111011010110)
