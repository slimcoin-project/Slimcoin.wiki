(this is still WIP!)

This document presents a proposal for an upgrade of Slimcoin to modern code.

The basic idea is to use **Peercoin 0.12** as a base. 

# Basic steps

* Change the basic parameters (address format/magic bytes, genesis block etc.) to be able to connect to the network and process transactions
* Remove all PPC checkpoints
* Revert all protocol-breaking PPC changes (see sub-document). Set all protocol version changes to 0.
* Add DCrypt
* Change Proof of Work and Proof of Stake parameters
* Add Proof of Burn