(this is still WIP!)

This document presents a proposal for an upgrade of Slimcoin to modern code.

The basic idea is to use **Peercoin 0.12** as a base, and modifying it gradually until it becomes compatible 1) reading the SLM blockchain and 2) creating blocks.

# Basic steps

(these steps should be followed approximately in this order)

1. Change the basic parameters (address format/magic bytes [base58/bech32 prefixes], standard port and RPC port, pchmessagestart, file names etc.) to be able to connect to the network and process transactions (located mostly in chainparams.cpp in the new code, in the old code mostly in main.cpp)
2. Remove all PPC checkpoints (they're located in chainparams.cpp and kernel.cpp)
3. Revert all protocol-breaking PPC and BTC changes (see sub-document), i.e. hard and soft forking changes. Set all protocol version blockheights to a non-reachable number, or comment them out. (see note below)
4. Add DCrypt
5. Change Proof of Work and Proof of Stake parameters
6. Test processing of PoW and PoS blocks.
7. Add Proof of Burn and test processing of PoB blocks.
8. Test mining and fix possible problems.
9. Test PoS minting
10. Test PoB minting

There is a document where some of the parameter changes needed for steps 1,4,5 and 7 were detailed by an earlier developer (TODO: upload and link to it)

# List of protocol breaking and other important changes

See [this wiki sub-page](https://github.com/slimcoin-project/Slimcoin/wiki/Slimcoin-upgrade-path:-Protocol-breaking-changes-in-PPC) for a list of protocol breaking changes and important policy/other updates. Most of these changes are assigned to a protocol version, so they will be ignored if simply the ProtocolSwitchTime variable is adjusted (see below). Some have to be reverted manually.

# Note about protocol breaking changes

Reverting the changes does not mean reverting the commit associated with it. Instead, the commit has to be revised and it has to be analysed what it changes concretely.

Protocol breaking changes can occur in two forms: hardforks (updates completely incompatible with old code and/or relaxing of existing rules, old clients will fork away) or softforks (tightening of existing rules, i.e. old clients may produce incompatible transactions but won't fork away simply checking the blockchain).

For compatibility it has to be made sure neither hardforks nor softforks get activated in the updated Slimcoin code. Even softforks can enable functionality in updated clients not supported by older ones (e.g. Segwit transactions, Taproot scripts), and thus old clients would fork away if they try to mine blocks not containing the new functionality.

Some of the protocol breaking changes, particularly the hardforks concerning the PoS algorithm (which is different in SLM anyway), contain a timestamp where a new "protocol version" is activated (an example variable is nProtocolV06SwitchTime in kernel.cpp). 

When reviewing each of these changes it is necessary to ensure the new protocol version doesn't get activated on SLM (they may be activated in the future but not in the first version after the code upgrade). This means, one has to make sure the timestamp associated with the version isn't reached. 

NOTE: The old Slimcoin code also has the protocol switches in kernel.cpp (nProtocolXXSwitchTime, with XX being 03, 04 and 05). It seems SLM is currently using protocol v03, and two more protocol switches (04 and 05) were set to UNIX timestamps far in the future. Thus when updating kernel.cpp the same strategy can be used: simply choose an Unix timestamp so far in the future it will never be reached.