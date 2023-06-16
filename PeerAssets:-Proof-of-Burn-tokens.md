A **PoB-Based Token** is a special kind of asset on the Slimcoin blockchain that tracks **burn transactions**.

The rule for a PoB Based Token is: **every address owner who has burnt Slimcoins has the right to create the same quantity of a PoB-based token**.

As of 2023, this token has been implemented in PeerAssets with the [Address-Tracker Token]() technology and is currently being tested.

(Note: This is not a full spec, still WIP.)

# Implementation

PoB-based tokens can be implemented with a modified version of [PeerAssets](https://github.com/PeerAssets).

Proposed basic implementation concept based on PeerAssets:
* Every distinct PoB based token is created with a deck spawning transaction.
* Instead of giving the deck creator the right to issue tokens ("CardIssue" in PeerAssets), tokens can be created by any address that has sent coins to the Slimcoin burn address. Every burn transaction needs an own CardIssue transaction, which is called *claim transaction*. As with normal PeerAssets Card Issue transactions, this transaction can also be used to make a payment to someone, to prevent blockchain bloat.
* For this kind of token, the Proof-of-timeline mechanism needs to check additionally if the claim transaction was valid, i.e. is referencing a valid burn transaction from the same address and that there is no more than one card issuance per burn transaction. Otherwise, only the standard PeerAssets checks are needed.
* According to the AT token standard version 01, if a burn transaction had more than one input, the address/key which sent the first input is credited with tokens. This address/key has to be used to claim the tokens.

# Economic considerations

PoB-based tokens are limited by the balance of the burn address. Thus, they have an advantage with respect to arbitrarily generated tokens. However, their value depends on the economy behind it - e.g. if they are traded and used for other transactions. In this aspect, they are equal to other crypto-assets.

PoB-based tokens create additional incentives to burn coins, if they have a value.

Pure PoB-based tokens are not securities, as there is no central party in control of the tokens. They have no identifiable issuer, so in the European Union they aren't regulated by Markets in Crypto-Assets (MiCa) regulation. (In theory one could create PoB tokens with an additional "premine", these would be considered securities and fall under MiCa regulation. This option is not supported by the AT protocol.)

# Multiple PoB-based tokens

In theory, there can be multiple PoB based tokens in parallel. This cannot be prevented, as all kind of data can be stored in OP_RETURN transactions and every asset creator is free to "track" any other blockchain parameter or asset, and thus can track the PoB address. However, only PoB tokens that see some usage can have any value.

# Possible use cases

## Slimweb token

A Slimweb token could be used for payments and tips to site owners and content creators on Slimweb. While it first would exist on the Slimcoin main chain, in the future it could be transferred to a sidechain, improving scalability.

## Proof of Donation concept

The [Proof of Donation Token](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens) concept in its current (alpha) state uses a PoB token to control the voting rights of the first epochs, before enough PoD tokens are distributed. The voting rights allow users of the token to vote for proposals for which donations are collected.

For a similar concept see also "Shareholder Voting" at the [PeerAssets site](https://github.com/PeerAssets/WhitePaper).
