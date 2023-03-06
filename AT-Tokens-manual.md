This is a short manual for the alpha and beta versions of the **address-tracking (AT) Token**, which can be used as **Proof of Burn token**. 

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

It is not recommended to transfer coins to the tracked address with the unmodified, simple native methods of your client. The reason is that your wallet contains multiple (dozens) of addresses, and Core-based clients will select the coins automatically from your wallet, and so you'll only see after the transaction which addresses could become credited.

Thus it's recommended to use one of those two methods:

1) Pacli.

This is by far the preferred method, at least if working on the command line. The pacli commands are optimized for simplicity and can be extended by the PeerAssets team to cover most use cases, without intervention of the core coin client developers. In addition, you can assign labels to addresses, so once your donation is confirmed you can proceed seamlessly to the coin issuance step.

The command to create a donation transaction is the following:

    pacli at create_tx TRACKED_ADDRESS AMOUNT [--sign --send]

Parameters:

   * AMOUNT: amount to donate/transfer/burn
   * TRACKED_ADDRESS: address where to send the coins (Note: this parameter will be replaced by the DECK ID).

Optional:

   * --tx_fee: Specify a transaction fee (default: 0.01)
   * --change_address: Specify a different change address. This is recommended for privacy reasons.
   * --input_address: You can specify a different address of your wallet to get the tokens credited there. Not really recommended besides from some special cases, better create a new address in pacli and change to it via set_main.

2) Coin control.

If you prefer using a graphical client, Coin control is the method of choice. Select the coin you want to use from the **Coins** tab.

(next paragraph is open for discussion!)

**IMPORTANT**: Currently, for simplicity reasons, it is required that all coins which are spent in a donation transaction come from the same address. This is only guaranteed if you use the pacli/coin control methods.

It is not trivial to credit coins to multiple addresses used for this donation/burn/investment. A solution is currently discussed.

### Step 2: Issuing the cards

After the donation transaction has been confirmed, you can create a so called "card issue" transaction with the exact number of cards you're permitted to create. This number is calculated by the following simple formula: **coins_transacted * multiplier** (the coins_transacted are those which effectively reach the tracked address, the change is subtracted from it!).

You can see the multiplier with the following command:

    pacli deck at_info DECK_ID

It's not possible to assign AT tokens automatically "by the blockchain" when you donated, because the transactions need your signature. You can, however, issue tokens from the moment on your donation transaction gets a single confirmation, and need no approval from another party (e.g. the deck issuer).

The **card claim_at_tokens** command takes care of most details when issuing AT tokens.

    pacli card claim_at_tokens DECK_ID TX_ID [ --amount [AMOUNT] --receiver [RECEIVER] --locktime LOCKTIME ][--verify][--sign][--send]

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

In the case you want to distribute the cards to a different address or to several receivers, you can do so with the optional --amount argument. But take care of two things:
* Both the AMOUNT parameter and the RECEIVER parameters are lists. Their number of items must be the same, because each amount item corresponds to an receiver item (Example: --amount [AMOUNT_RECEIVER1, AMOUNT_RECEIVER2] --receiver [RECEIVER1_ADDRESS, RECEIVER2_ADDRESS]
* The amounts must sum exactly *the amount you donated multiplied by the multiplier of the deck*. Otherwise, PACLI will throw an error (and your issuing transaction would be invalid and not credit you any coins, so you lose the transaction fees). 

Like with the *deck at_issue* command, you must use the --sign and --send parameters to effectively send the transaction and include it into the blockchain.

### Testing the issuance

To test if everything went well, once your transaction has one confirmation, type:

    pacli card balances DECKID

If everything went well (only if the transaction was confirmed!), you should see your address into the list with the assigned number of tokens.