Welcome to the akhcoin wiki!

To fully understand these articles you are supposed to be familiar with such concepts as blockchain, hashes, asymmetric cryptography, etc.

## Technical problems software engineer faces while implementing blockchain/cryptocurrency platform

1. [Peer-to-peer network](/alholm/akhcoin/wiki/Peer-to-peer-network)
2. [Cryptography](/alholm/akhcoin/wiki/Cryptography)
3. [Consensus algorithm](/alholm/akhcoin/wiki/Consensus-algorithm)
4. [Time](/alholm/akhcoin/wiki/Time)
5. [Double spending problem](/alholm/akhcoin/wiki/Double-spending-problem)
6. [Other attacks](/akhcoin/wiki/Other-attacks)
7. [Data storage](/akhcoin/wiki/Data-storage)
8. [Miscellaneous](/alholm/akhcoin/wiki/Miscellaneous)

### Problems with current implementation
1) New transaction may disappear if someone didn't include it in block. Increasing valid period leads to replaying possible
2) Transactions created at the end of production period get lost
3) Too many peers stored
