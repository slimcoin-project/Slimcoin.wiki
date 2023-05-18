(this is still WIP!)

This document presents a proposal for an upgrade of Slimcoin to modern code.

The basic idea is to use **Peercoin 0.12** as a base, and modifying it gradually until it becomes compatible 1) reading the SLM blockchain and 2) creating blocks.

# Basic steps

(these steps should be followed approximately in this order)

* Change the basic parameters (address format/magic bytes [base58/bech32 prefixes], standard port and RPC port, file names etc.) to be able to connect to the network and process transactions (located mostly in chainparams.cpp)
* Remove all PPC checkpoints (they're located in chainparams.cpp and kernel.cpp)
* Revert all protocol-breaking PPC and BTC changes (see sub-document), i.e. hard and soft forking changes. Set all protocol version blockheights to a non-reachable number, or comment them out. (see note below)
* Add DCrypt
* Change Proof of Work and Proof of Stake parameters
* Test processing of PoW and PoS blocks.
* Add Proof of Burn and test processing of PoB blocks.
* Test mining and fix possible problems.
* Test PoS minting
* Test PoB minting

# Note about protocol breaking changes

Reverting the changes does not mean reverting the commit associated with it. Instead, all really protocol breaking changes contain a timestamp where a new "protocol version" is activated (an example variable is nProtocolV06SwitchTime in kernel.cpp). This can be hardforks (updates completely incompatible with old code and/or relaxing of existing rules, old clients will fork away) or softforks (tightening of existing rules, i.e. old clients may produce incompatible transactions but won't fork away simply checking the blockchain).

When reviewing each of these changes it is necessary to ensure the new protocol version doesn't get activated on SLM (they may be activated in the future but not in the first version after the code upgrade). This means, one has to make sure the block height associated with the version isn't reached. (I'm not sure if setting the block height to 0 is the correct way to do this, or it has to be commented out, or set to an extremely high value.)