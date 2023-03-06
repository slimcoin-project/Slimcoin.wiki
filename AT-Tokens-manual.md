# Installation instructions

Clone the following repos from Github:

* https://github.com/d5000/pacli
* https://github.com/d5000/pypeerassets

Change in both to the **slm** branch. The branches are the same than those enabling the **Proof of Donation** token.

Install them via the setup.py feature.

# Usage

The usage currently is not fully user-friendly, as PACLI still lacks some features.

## Requirements

To use AT tokens you need a headless client of a bitcoin-based cryptocurrency (the AT mechanism was developed for Slimcoin and Peercoin, so other coins will need additional porting). Slimcoin is (as of March 2023) fully working.

Examples: peercoind, slimcoind

## Create an AT deck

AT tokens are created with the **deck at_spawn** command. This creates a transaction which registers the token on the blockchain and defines its rules. To broadcast the transaction, you have to use the --sign and --send commands, without them it will result in a dry run which can be useful for testing.

   The txid of the transaction is the so-called **deck_id** which identifies the token in the network (if you forgot to store it, you can find the deck with the **pacli deck find TOKEN_NAME** command, with TOKEN_NAME being the token name).

       pacli deck at_spawn TOKEN_NAME TRACKED_ADDRESS [ --number-of-decimals DECIMALS --multiplier MULTIPLIER --locktime LOCKTIME --verify --sign --send ]

   Mandatory parameters:

   * TOKEN_NAME: name of the token (warning: names are not unique!)
   * TRACKED_ADDRESS: address which is tracked (e.g. the address where donations have to be sent)

   Optional parameters:

   * DECIMALS: You can create tokens with or without decimals. Default is 2 (i.e. values can go down to 0.01).
   * MULTIPLIER: You can create tokens where users are assigned multiple units per coin unit sent to the tracked address. For example, a token with multiplier 1000 will create 10 tokens for 0.01 coins sent to the address. Default is 1.
   * LOCKTIME: The locktime value of the transaction, useful for some kinds of contracts.

   * --verify - verifies the transaction 
   * --sign - signs the transaction
   * --send - broadcasts the transaction

   (For users with experience with PeerAssets: pacli **deck at_spawn** is a simple wrapper for the **deck spawn** command. It creates additional metadata (asset_specific_data) for the AT token.) 

## Initialize deck (mandatory for all users)

All users have to initialize the deck. This step is needed to ensure your wallet knows about the token. For this purpose a special key/address (a [P2TH](https://peercoin.github.io/P2TH/) address) is imported into your wallet, to enable you to track all transactions related to the token.
 
(If this step wasn't performed, you would have to scan the whole blockchain for tokens before making any operation, which could last hours or days.)

       pacli deck init DECK_ID

## Issuing Tokens

### Step 1: Donation transaction (transaction to the tracked address)

To be able to issue valid tokens, you must transact some coins to the tracked address. We will call this transaction **donation transaction**, even if it may not be a donation in some cases. Save the transaction ID (txid), we will need them in Step 3.

**IMPORTANT 1**: Take into account that the Core-based clients will select an address from your wallet to make you donation. Thus, it's strongly recommended to use **Coin Control** for the donation so you make sure you select the address you want later use to issue your tokens.

**IMPORTANT 2**: Currently, for simplicity reasons, it is required that donation transactions must have a **single input**. That means: You should use Coin Control and select an input for the donation which contains more coins than the amount yo want to spend. (Reason: It would require additional resource usage to check donation transactions with more than one input.) **note: this is to be changed probably: you can have multiple inputs, and the address of the input(s) with most coins spent in the transaction will be fully credited.**

### Step 2: Import address into PACLI

If you are the deck issuer and have used the same address for the donation transaction, then you may be able to skip this step. In most cases, however, you will have to import the address into PACLI.

* First, export the private key of the address with your cryptocurrency client which manages the wallet containing the address you donated from. Usually, the command is **dumpprivkey** and it will give you a key in the so-called WIF format. 
* Second, import the private key into PACLI and assign it an ID:

      pacli new_privkey --wif --key KEY --keyid KEY_ID

  * KEY - key you exported from your wallet, in WIF format
  * KEY_ID - name for the key under which it will be stored by PACLI in the keyring of your operating system.

* Third, make the new privkey the main one:

      pacli set_main KEY_ID [ --backup BACKUP_ID | --force ]

   * KEY_ID has to be the same ID used in the previous step.
   * BACKUP_ID will store the current main PACLI key in a different location. If you don't need that (e.g. if you already stored the main key in another location), use --force instead.

### Step 3: Issuing the cards

After the donation transaction has been confirmed, you can create a so called "card issue" transaction with the exact number of cards you're permitted to create. This number is calculated by the following simple formula: **coins_transacted * multiplier**. You can see the multiplier in the column asset_specific_data of the deck, where it is the last number shown.

It's not possible to assign AT tokens automatically "by the blockchain" when you donated, because the transactions need your signature. You can, however, issue tokens from the moment on your donation transaction gets a single confirmation, and need no approval from another party (e.g. the deck issuer).

The **card at_issue** command takes care of most details when issuing AT tokens.

    pacli card at_issue DECK_ID TX_ID [ --amount [AMOUNT] --receiver [RECEIVER] --locktime LOCKTIME ][--verify][--sign][--send]

* DECK_ID - ID of the deck of the token.
* TX_ID - The transaction id of the donation transaction.

Optional:
* AMOUNT = list of the amounts issued to a single address or different addresses (see below)
* RECEIVER = list of receivers (see below)
* LOCKTIME = locktime
* --verify - verification with cointoolkit (not working)
* --sign - sign the transaction
* --send - broadcast the transaction

#### Examples and cases

The most simple case is when you want to issue all cards to yourself (the same address you donated from). In this case, you only need to provide the DECK_ID and the TX_ID. This is always recommended, because then the software takes care of the exact amount and the multiplier.

In the case you want to distribute the cards to a different address or to several receivers, you can do so. But take care of two things:
* Both the AMOUNT parameter and the RECEIVER parameters are lists. Their number of items must be the same, because each amount item corresponds to an receiver item (Example: --amount [AMOUNT_FOR_RECEIVER1, AMOUNT_FOR_RECEIVER2] --receiver [RECEIVER1_ADDRESS, RECEIVER2_ADDRESS]
* The amounts must sum exactly *the amount you donated multiplied by the multiplier of the deck*. Otherwise, PACLI will throw an error (and your issuing transaction would be invalid, so you lose the transaction fees). 

Like with deck at_issue, you must use the --sign and --send parameters to effectively send the transaction and include it into the blockchain.

### Testing the issuance

To test if everything went well, type:

    pacli deck balances DECKID

If everything went well, you should see your address into the list with the assigned number of tokens.