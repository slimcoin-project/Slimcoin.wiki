The **Pacli Extended Tools** are a collection of small tools and commands for Pacli which allow some additional functionality.

They allow to:

* store and retrieve labels for decks, proposals, and addresses. These can be used as parameters for transactions (see "Labels" part below).
* store checkpoints of the chain (block hashes of a specific height) and realize re-org tests

For these purposes, Extended Tools use a JSON-based configuration file which allows to store a large variety of data types without needing a database.

## Labels

In general, to assign a label to an object of a category like deck id, proposal id, transaction etc., the syntax is the following:

`pacli tools store_OBJECTCATEGORY LABEL OBJECT`

To retrieve the value for the label, type:

`pacli tools show_OBJECTCATEGORY LABEL`

And to retrieve the values for all stored objects of category, type:

`pacli tools show_stored_OBJECTCATEGORYs`

Labels for **decks** and **proposals** which were stored with this method can be used in PoD/PoB tokens commands and transactions. Simply insert them in the command every time the full Deck ID / Proposal ID is required. An example:

`pacli proposal list DECK`

Here, the DECK parameter can be either the Deck ID or a label that was assigned to the deck before with the `pacli tools store_deck` command.

### Decks and proposals

To store and retrieve deck IDs:

`pacli tools store_deck LABEL DECK_ID`

`pacli tools show_deck LABEL`

`pacli tools show_stored_decks`

To store and retrieve proposal IDs:

`pacli tools store_proposal LABEL PROPOSAL_ID`

`pacli tools show_proposal LABEL`

`pacli tools show_stored_proposals`

Note: You will always store the complete ID of the deck or proposal, which is the transaction ID that created the deck or proposal.

### Transactions

While transactions are stored in your wallet, when using the DEX, it is useful to be able to retrieve some transactions with a label.

In DEX operations, after the exchange modalities have been exchanged, the *exchange transaction* is created by the party who sells the tokens. This exchange transaction is only partly signed, so it won't be stored in your wallet nor in the mempool, and will be lost once you disconnect your client. With store_transaction, you can assign it a label like with objects like decks.

The TXHEX parameter is the whole partly signed transaction in HEX format, as it is printed out by the DEX command `new_exchange`. It is generally more than 200 characters long, so it's easy to not confuse it with the transaction ID.

`pacli tools store_transaction LABEL TXHEX`

`pacli tools show_transaction LABEL`

`pacli tools show_stored_transactions`

If the transaction is fully signed, you can also use the TXID as a label, which will be extracted automatically. Fully signed transactions are normally be stored in the wallet once they are sent. But if a transaction is meant to be private at first, then this feature may be useful. Retrieve the TX simply with show_transaction, using the TXID as the label.

Warning: If you use this with a partly signed transaction like the DEX example mentioned above, the TXID you get will not be the final TXID! For this reason it is strongly discouraged to use this command for partly or not signed transactions.

`pacli tools store_tx_by_txid TXHEX`

`pacli tools show_transaction TXID`

### Addresses

Storing addresses with the extended tools provides some advantages compared to the usage of the extended keystore which uses the keyring of the operating system. Above all, Windows users will be able to list all stored addresses with their balance. Additionally, address retrieval is faster, and does not expose sensible information like private keys because only the address is stored.

`pacli tools store_address LABEL ADDRESS`

`pacli tools show_address LABEL`

`pacli tools show_stored_addresses`

To see which label an address has been assigned this command can be used:

`pacli tools show_address_label ADDRESS`

Additionally there are some more commands to store the addresses in the keyring also in the config file:

`pacli tools store_addresses_from_keyring`

`pacli tools store_address_from_keyring LABEL`

## Checkpoints and re-org tests

Checkpoints are block hashes of a certain height of the blockchain. They allow to check if there was a blockchain reorganization ("reorg"), because in this case, there will be another block hash for the observed height. Short reorgs are not uncommon and normally harmless; very likely the client has simply downloaded a stale (called often *orphan*) block or a couple of them. Reorgs can however also be a sign for a double spend attack.

Each time a PoD token or DEX transaction has been conducted with pacli, a checkpoint is automatically saved, and it is checked if the last checkpoint is still valid. You can do these steps however also manually:

`pacli tools store_checkpoint HEIGHT`

`pacli tools show_checkpoint HEIGHT`

`pacli tools show_stored_checkpoints`

A manual re-org check can also been conducted at any time:

`pacli tools reorg_check`

It will show if the most recent block stored as a checkpoint is still on the chain your client is following.

Old checkpoints are normally not necessary to be kept, as long range attacks of hundreds or thousands of blocks are very, very unlikely. Thus you can regularly prune old checkpoints. The depth parameter can be used to control which checkpoints are deleted, the default is to keep all checkpoints referring to one of the last 2000 blocks.

`pacli tools prune_old_checkpoints [DEPTH]`

To delete a single checkpoint (useful if a stale block was stored):

`pacli tools delete_checkpoint HEIGHT --now`
