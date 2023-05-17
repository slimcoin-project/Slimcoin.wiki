(this is still WIP!)

This document presents a proposal for an upgrade of Slimcoin to modern code.

The basic idea is to use **Peercoin 0.12** as a base. 

# Basic steps

* Change the basic parameters (address format/magic bytes, genesis block etc.) to be able to connect to the network and process transactions
* Remove all PPC checkpoints
* Revert all protocol-breaking PPC and BTC changes (see sub-document), i.e. hard and soft forking changes. Set all protocol version blockheights to a non-reachable number, or comment them out.
* Add DCrypt
* Change Proof of Work and Proof of Stake parameters
* Test processing of PoW and PoS blocks.
* Add Proof of Burn and test processing of PoB blocks.
* Test mining and fix possible problems.
* Test PoS minting
* Test PoB minting