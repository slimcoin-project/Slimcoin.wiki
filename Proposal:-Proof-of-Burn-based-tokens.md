A **PoB-Based Token** is a special kind of asset on the Slimcoin blockchain that tracks **burn transactions**.

The rule for a PoB Based Token is: **every address owner who has burnt Slimcoins has the right to create the same quantity of a PoB-based token**.

NOTE: As of 2023, this token has been implemented in PeerAssets and is currently being tested.

# Implementation

PoB-based tokens can be implemented with a modified version of [PeerAssets](https://github.com/PeerAssets).

Proposed basic implementation concept based on PeerAssets:
* Every distinct PoB based token is created with a deck spawning transaction.
* Instead of giving the deck creator the right to issue tokens ("card issuance" in PeerAssets), tokens can be created by any address that has sent coins to the Slimcoin burn address. The easiest way is probably that every burn transaction needs an own Card Issuance transaction. Maybe it is also possible to use the burn transaction itself as Card Issuance Transaction (to prevent innecessary blockchain bloat).
* For this kind of token, the Proof-of-timeline mechanism needs to check additionally if the card issuance transaction was valid, i.e. is referencing a valid burn transaction from the same address and that there is no more than one card issuance per burn transaction. Otherwise, only the standard PeerAsset checks are needed.

# Economic considerations

PoB-based tokens are limited by the balance of the burn address. Thus, they have an advantage with respect to arbitrarily generated tokens. However, their value depends on the economy behind it - e.g. if they are traded and used for other transactions. In this aspect, they are equal to other payments.

PoB-based tokens create incentives to burn coins, if they have a value.

Pure PoB-based tokens are not securities, as there is no central party in control of the tokens. In theory, however, there could be tokens with an additional "premine", these can be considered as securities in some cases.

# Multiple PoB-based tokens

In theory, there can be multiple PoB based tokens in parallel. This cannot be prevented, as all kind of data can be stored in OP_RETURN transactions and every asset creator is free to "track" any other asset, and thus can track the PoB address. However, only PoB tokens that see some usage can have any value.

# Possible use cases

## Slimweb token

A Slimweb token could be used for payments and tips to site owners and content creators on Slimweb. While it first would exist on the Slimcoin main chain, in the future it could be transferred to a sidechain, improving scalability.

## Proof of Donation concept

A possible hybrid Proof of Donation concept can use a token that tracks:

* burnt coins
* coins sent to a donation address

This token can be used to vote for proposals for donations (See also "Shareholder Voting" at the [PeerAssets site](https://github.com/PeerAssets/WhitePaper) ).

NOTE: This hybrid token was also implemented in 2023, but PoB is only being considered in an initial phase until there is distribution due to PoD.