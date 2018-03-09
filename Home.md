Welcome to the akhcoin wiki!

To fully understand these articles you have to be familiar with such concepts as blockchain, hashes, asymmetric cryptography, etc.

## Technical problems software engineer faces while implementing blockchain/cryptocurrency platform

1. [Peer-to-peer network](https://github.com/alholm/akhcoin/wiki/Peer-to-peer-network)
2. [Cryptography](https://github.com/alholm/akhcoin/wiki/Cryptography)
3. [Consensus algorithm](https://github.com/alholm/akhcoin/wiki/Consensus_algorithm)
4. [Time](https://github.com/alholm/akhcoin/wiki/Time)
5. [Double spending problem](https://github.com/alholm/akhcoin/wiki/Double_spending_problem)
6. [Other attacks](https://github.com/alholm/akhcoin/wiki/Other_attacks)
7. [Miscellaneous](https://github.com/alholm/akhcoin/wiki/Miscellaneous)

### Problems with current implementation
1) New transaction may disappear if someone didn't include it in block. Increasing valid period leads to replaying possible
2) Transactions created at the end of production period get lost
3) Too many peers stored
