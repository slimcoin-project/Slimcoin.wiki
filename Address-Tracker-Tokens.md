**Address-Tracker Tokens** is a PeerAssets extension allowing tokens (working title: "AT Tokens") which track a specific address. It allows the issuance of AT tokens to all addresses which have spent coins to that address.

**WARNING**: Address-Tracker Tokens is still alpha-quality software. Do not use for productive purposes, as the rules of the tokens can still change. It is recommended to use it only on Testnet until beta launch.

**Note** This is the original token concept for a "Proof of Donation" token. Its development is currently (Q1 2021) on hold. For the future trustless proof-of-donation concept which involves voting look at the [Trustless Donation Tracker Token](/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens) (also called Proof of Donation token) draft.

# Concept and Use Cases

* Simple Proof of Donation tokens (with centralized funds management, but trustless distribution)
* [Proof of Burn tokens](https://github.com/slimcoin-project/Slimcoin/wiki/Proposal:-Proof-of-Burn-based-tokens): the tracked address can be unspendable, so "destroying" coins becomes rewarded by a token
* ICOs, where the tokens are automatically assigned after buying them (without intervention of the ICO issuer)

# Description and Terminology

## Terminology

In PeerAssets terminology, a **deck** is a token or asset currency, i.e. not an individual token but the ecosystem comprising the rules of this token. (To compare, an ERC20 token like the *Chainlink Token* would be called a "deck").

Individual transactions involving tokens are called **cards**.

## How AT tokens work

### Issuance and transactions
To create an AT token, an user has to first create an **AT deck**. This creates a transaction on the blockchain specifying the rules of the token. There are currently two things that can be defined when creating a deck:
* the **tracked address**
* a **multiplier**. This allows to create tokens where you receive a multiple of the coins for your donation. For example, a coin with a multiplier of 1000 allows a person which donated 0.1 coins to issue 100 tokens.

AT decks allow users that send coins to the tracked address (described here as **donation transactions**) to issue units of the token (**cards**) via a **card issue** transaction. The units can be freely used for payments like coins. Card transactions are on-chain transactions.

In a card issue transacion, the user has to reference the **txid** and the **vout** (output) which spends the coins to the tracked address. The vout is automatically added by the client.

### Double spend and double issuance prevention

Double spends are prevented by PeerAsset's **Proof of Timeline** system. This method uses a strict *first come first serve* approach: always the first transaction in the blockchain spending certain cards (first block, in the case of the same block, first transaction in block tx list) becomes valid and all others are invalid (*bogus* in PeerAssets terminology). (To give an example of a conflict situation: If an user owns 100 cards and creates 3 transactions of 40 cards in the same block, the last one is completely invalid even if it would spend 20 "valid" tokens, but the 20 tokens above the balance invalidate it).

The same mechanism is used to prevent an user is trying to create a **double card issue** transaction - i.e. he is trying to issue cards multiple times using the same donation transaction. In this case, again, always only the first issue transaction is valid, while all others, and all cards transactions that are based on it, become *bogus*.

### Characteristics

AT tokens have some **characteristics** that makes them different to many competitors (e.g. ERC20 tokens):

* They are **trustless** and do not really have an "owner". Once they are created, the rules are basically set in stone. The deck issuers (persons who launch the token) have no special rights. They cannot create additional units, he cannot add other addresses, and he cannot change the multiplier.
* They are not "distributed" by the creators of the token in the form of a smart contract with a loop "reacting" to donations. Instead, the system allows the donators to create an amount of tokens proportional to their donation amount. There are two advantages with this approach:
 * There is **no smart contract language with loops** involved.
 * The **token creator cannot run "out of gas"**, because the creation of the tokens is done by the donators themselves. The donators **pay transacion fees** for the card issue transaction, but they can use this transaction to make a payment, so the fees are not wasted.

The disadvantage is that the check, if a person is entitled to use a token, has to be performed each time a token is received. In tokens with less than hundreds of thousands of transactions this does not compromise resource usage very much, but a blacklist system is planned to be able to mark invalid transactions, as they won't become valid and thus blacklist files can be shared safely.
 
It's planned to add a second mode, where users would compete for block rewards. This mode uses a system which resembles the [Follow the Satoshi](https://eprint.iacr.org/2014/452.pdf) concept.

# Extensions

The software stack needs the following extensions:
* PACLI extensions. To use the command-line client comfortably with AT tokens, the functionality has been extended by some methods allowing uncomplicated issuance of AT assets, but also dealing with different addresses (the original PACLI only allows one address by account).
* PeerAsset extensions:
 * Custom parser, which controls the validity of AT token issuances. (at_parser.py)
 * Methods to identify AT tokens. (at_identify.py)
 * Tests (at_tests.py)

# Installation instructions

Clone the following repos from Github:

* https://github.com/d5000/pacli
* https://github.com/d5000/pypeerassets

Change in both to the AT branch.

Install them via the setup.py feature.

# Usage

The usage currently is not fully user-friendly, as PACLI still lacks some features.

## Requirements

To use AT tokens you need a headless client of a bitcoin-based cryptocurrency (the AT mechanism was developed for Slimcoin and Peercoin, so other coins will need additional porting)

Examples: peercoind, slimcoind

## Create an AT deck

You have to perform three steps to comfortably handle an AT token via Pacli.

1. First, create the token with the **deck at_spawn** command. This creates a transaction which "registers" the token on the blockchain and defines its rules. To broadcast the transaction, you have to use the --sign and --send commands, without them it will result in a dry run which can be useful for testing.

   The txid of the transaction is the so-called **deck_id** which identifies the token in the network (if you forgot to store it, you can find the deck with the **pacli deck find TOKEN_NAME** command, with TOKEN_NAME being the token name).

       pacli deck at_spawn TOKEN_NAME TRACKED_ADDRESS [ --number-of-decimals DECIMALS --multiplier MULTIPLIER --locktime LOCKTIME --verify --sign --send ]

   Mandatory parameters:

   * TOKEN_NAME: name of the token
   * TRACKED_ADDRESS: address which is tracked (e.g. the address where donations have to be sent)

   Optional parameters:

   * DECIMALS: You can create tokens with or without decimals. Default is 2 (i.e. values can go down to 0.01).
   * MULTIPLIER: You can create tokens where users are assigned multiple units per coin unit sent to the tracked address. For example, a token with multiplier 1000 will create 10 tokens for 0.01 coins sent to the address. Default is 1.


   * --verify - verifies the transaction 
   * --sign - signs the transaction
   * --send - broadcasts the transaction

   * (For PeerAsset users: pacli **deck at_spawn** is a simple wrapper for the **deck spawn** command. It creates the datastring (asset_specific_data) for the AT token.) 

2. Retrieve the P2TH address for the deck:

       pacli deck p2th DECK_ID

3. Import the P2TH address into your cryptocurrency wallet as watchonly address. You can assign it an accountname for better handling.

   Slimcoin:
       slimcoind importaddress P2TH_ADDRESS [accountname]

   Peercoin:
       peercoin-cli importaddress P2TH_ADDRESS [accountname]

   IMPORTANT: In contrast to other PeerAssets tokens, AT tokens don't give any special rights to the deck issuer. The deck issuer only has the right to define the tracked address and the multiplier. After that, he cannot issue tokens without transacting to the tracked address himself.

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