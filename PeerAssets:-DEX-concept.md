# Decentralized PeerAssets exchange

# Introduction

This describes a low-level protocol for a decentralized exchange (DEX) which allows to trade PeerAssets tokens, also called *cards*, to coins in a trustless way. All kinds of PeerAssets, including custom assets like PoD tokens or PoB tokens, can be traded with this mechanism.

It uses two transactions per exchange. The token seller first locks the coins until a certain block, in a way they can be only transferred to the coin seller's address. While this lock lasts, both parties create and broadcast a transaction which contains both the coin transaction and the token transfer (called *CardTransfer* in PeerAssets).

# Rationale

The basic idea is: If we can include both the CardTransfer and the coin transaction into a single *exchange transaction*, then the exchange process is atomic. This means that either both transfers take place or none of both. The transaction must be created and signed by both parties in a way it can't be altered by the other party (SIGHASH_ALL without ANYONECANPAY, which is anyway the default in Bitcoin-style transactions) after one of both has signed it.

However, if no other measures are taken, a certain mechanism in PeerAssets would allow the party who sells tokens to double-spend the CardTransfer part of the exchange transaction.

Let's call the party who wants to sell tokens to acquire coins *Tonia* (the Token seller), and their counterparty, who wants to acquire tokens for his coins, *Colin* (the Coin seller).

Tonia could simulate to cooperate with Colin, but just after the exchange transaction was published, she could create a new CardTransfer of all of her tokens on the address she used for the exchange to an alternative address she owns. If this double spend gets included in the blockchain before the exchange transaction, and the exchange transaction gets included afterwards, then Colin has transfered his coins to Tonia but the CardTransfer part of the exchange is invalid, because Tonia would not own the cards anymore at this specific moment. The *proof-of-timeline* transaction ordering principle of PeerAssets even would allow this attack if the double spend gets included in the same block than the exchange transaction but closer to the block header, thus there would be no reliable way for Colin to prevent the theft (e.g. by double-spending his own coins).

Thus an additional step is needed: Tonia must lock the tokens in a way they can only be transferred to Colin during a certain timeframe, limited by block heights. This prevents the attack, because any CardTransfer to another of her addresses would be invalid while the lock lasts.

There is a requirement for the exchange transaction which makes the process slightly more complicated: For PeerAssets, the sender of any CardTransfer is determined by the keypair/address (i.e. the user) which originally spent the output which became the *first input* of a transaction. Thus in the here described scenario the sender of the exchange transaction would have to be Tonia, meaning that she has to contribute an unspent output (UTXO) to be used as the *first input* of this transaction.

# Basic steps

Tonia owns Tokens (PeerAssets cards) and wants to exchange them for coins with Colin. They have already agreed on a price (the price finding/order matching process and also the communication is not part of this protocol and should be done by external applications). The process takes place in three major steps:

## Step 1: Card Offer

Tonia creates a CardOffer: She locks the cards she wants to trade until a block X in the future, so that during this period they can only transferred to Colin's address. This is a special CardTransfer transaction using the new card properties *locktime* (value: block X), *lockhash* (value: hash of the public key corresponding to Colin's address) and *lockhash_type* (value: type of the address or hash, the default value corresponds to a P2PKH address).

The default behaviour is that Tonia will lock the tokens on the same address they originated. However, Tonia can also move her tokens between addresses with this step. The tokens will be locked on the address which is defined as the *receiver* of this CardTransfer.

## Step 2: Creation of the Exchange Transaction

Tonia now asks Colin to tell her which UTXO she should include into the exchange transaction to provide the coins he will sell. This is not dangerous for Colin, as he does *not* sign the UTXO in this step, so Tonia cannot spend it.

(For simplicity reasons, in this first prototype of the exchange protocol Colin should provide *a single input* which contains all the coins he wants to sell, not a list of inputs.)

Tonia now creates an ExchangeTransaction from the following elements:

**Inputs**:

   1. An UTXO coming from the address where the coins Tonia locked in Step 1 (CardOffer) reside, as first input (input A), indicating that she is the sender of the CardTransfer. This utxo does not need to contain more than the minimal possible amount (0.01 in Slimcoin).
   2. Colin's UTXO with the coins to sell as second input (input B). Tonia only needs the transaction ID and the output number at this time.

**Outputs**:

   1. Output to a [P2TH](https://peercoin.github.io/P2TH/) address as part of CardTransfer
   2. OP_RETURN output containing the CardTransfer metadata.
   3. To Colin: Output with the minimum amount of coins (in Slimcoin, 0.01 SLM), created as part of the PeerAssets protocol, indicating that he is the receiver of the CardTransfer.
   4. To Tonia: coins to be traded for cards, plus the amount of input 1 [note1][note2].
   5. To Colin: change (optional).

[note1]: Colin should pay the transaction fees of the exchange transaction, as Tonia paid fees for her CardOffer transaction. In this case Tonia will get back all her coins from the UTXO she contributed.
[note2]: In the prototype this amount is split into two outputs: the traded coins, and the value of input A, for more transparency and better debugging. This is however in principle innecessary and causes a higher transaction size, so in the final version it will be a single output.

Tonia now signs her input (with SIGHASH_ALL, being careful to not include anyonecanpay -- see attack attempts). She now transmits the whole hex string of the partly signed transaction to Colin. The transmission process can be with any messaging system (an user-friendly Dex application could include that part) and there is no way for third parties to steal coins.

## Step 3: Finalization of the Exchange Transaction

Having received the Exchange Transaction, Colin signs his input, making the transaction ready for inclusion in the blockchain. He now broadcasts the transaction. Once the transaction is confirmed, the process is complete: Tonia owns the coins from output 4 from Colin, and Colin owns the tokens in the included CardTransfer.

## Possible cancellations

Both parties can cancel the exchange during the process.

1. Colin can cancel the exchange after the CardOffer by simply not signing/broadcasting the Exchange Transaction. In this case, Tonia loses the transaction fees for her CardOffer (this "optionality" disadvantage is also present in atomic swap protocols).
2. Tonia can cancel the exchange by simply not creating/publishing the Exchange Transaction. She would then lose her own fees for the CardOffer, Colin wouldn't lose anything as he hasn't signed anything yet.
3. After having sent the partly signed ExchangeTransaction to Colin, both Tonia and Colin can cancel the exchange until the Exchange Transaction is included in a block, by double spending their respective input (A or B).

Neither of these cancellation mechanisms can be used to steal coins, in theory they can however be used as an attack against the privacy of the other party (i.e. to associate their address, for example, with a forum or messenger identity), so *neither of both parties should not re-use an address for their Exchange transaction*.

## Possible attack vectors and counter-measures

An exchange should be trustless and safe if the coin-selling party (Colin) takes into account and prevents a few possible attack scenarios, which are all extremely unlikely.

* Tonia could delay the creation and publishing of the ExchangeTransaction until the end of the locktime, attempting to trick Colin into signing and broadcasting it after the locktime; she would have then the possibility to double-spend the transfer like explained above. (Both parties thus should agree that if Tonia doesn't send the transaction enough blocks before the locktime ends, Colin won't broadcast it, or the process would have to be repeated.)
* Tonia could trick Colin to use "anyonecanpay" when he signs the Exchange Transaction. This perhaps would allow her to add a new input as the first one, making the CardTransfer invalid while the coin transaction stays valid. This would of course not be a function of any Dex app, so Tonia would have to conduct that attack manually. (I'm not sure about this one, but it would only be possible with a forked/hacked Dex app).
* An 51% attack by Tonia is also possible, she could double-spend the tokens and place this transaction before the ExchangeTransaction via a re-org, in a way both transactions are confirmed after the locktime's end. As such an attack is costly if launched for more than a few blocks, a good countermeasure would be to agree to chose a long locktime and broadcast the exchange transaction several dozens of blocks before the end of the locktime.
* Another 51% attack chance by Tonia would be to create a reorg chain without the CardOffer but containing the CardExchange; with this strategy she can avoid to have to mine until the locktime's end. This risk can also be minimized by Colin, if he broadcasts the ExchangeTransaction several dozens of blocks after the CardOffer.

Of course an 51% attack should be prevented by the coin's consensus, and the last two attacks are not really different from "normal" 51% attacks. The scenarios, however, should be known by the traders, as they give good arguments to choose relatively long locktimes (several dozens to hundreds of blocks). The optimal strategy for Colin is always to broadcast the ExchangeTransaction near the middle between the CardOffer and the end of the CardOffer locktime.

# Limitations

* Card-to-card trades (one token for another one) are not possible with this method. The reason is that PeerAssets only allows CardTransfers from one sender inside a transaction, and a card-to-card trade would need two CardTransfers inside this transaction with different senders (one for each party of the trade).

# Code changes

The main changes to the core PeerAssets code are three new properties of the CardTransfer class: *locktime*, *lockhash* and *lockhash_type*, and a rework of the *DeckState* class.

### Card property *locktime*

Indicates a block height. The whole amount moved in the CardTransfer (regardless of the destination address(es)) will be locked until this block height.

*locktime* can be used without *lockhash* for other use cases besides the DEX, a possible use case is of parents wanting to allow access of tokens to their child at a specific age. The use cases are similar to Bitcoin Script's CheckLockTimeVerify.

### Card property *lockhash*

If used together with *locktime*, then the locked amount of cards can be used for CardTransfers to any user which can fulfill the conditions. In the DEX use case, it's the *address* corresponding to a hash of a public key. There can be possibly use cases without locktime, but this is currently not supported.

### DeckState changes

* new property *DeckState.locks*, a dictionary showing all locked card amounts by hash/address and expiration of locktime
* in *DeckState._process()*, anytime a CardTransfer with a locktime is detected, the locktime and sender is added to DeckState.locks. If also lockhash and lockhash_type are detected, these properties are added too.
* when *DeckState._process()* detects a CardTransfer, it checks if a lock is active for that address. If the value of the CardTransfer is higher than the "free" (unlocked) coins owned by the address, the CardTransfer becomes invalid (it will not even be partly carried out). The only exception is when a *lockhash* was defined and the CardTransfer goes to the address corresponding to this hash, then it's valid. (If a CardTransfer violates this rule, it is invalid even if it also transfers some cards to the address corresponding to the lockhash.). [note3]

[note3] If there are multiple locks from an address to a lockhash, it isn't necessary to unlock all locks with a separate transaction. It is possible to unlock them in one single transaction.