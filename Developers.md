**Slimcoin needs developers!** The original developer, unfortunately, has abandoned the coin. There were some important improvements by other developers but there is still no stable development team.

As a Slimcoin developer, you can be part of the team behind one of the most revolutionary innovations in decentralized payment systems and of a exciting economic experiment. Slimcoin, as the **first Proof of Burn coin**, has the potential to be, in the future, the **most stable and usable cryptocurrency** out there - the cryptocoin for the masses that Bitcoin still fails to be. Proof of Burn is a major achievement because of its extreme long-term orientation and its unique economic model - **[here is why](https://github.com/slimcoin-project/Slimcoin/wiki/The-magic-of-Proof-of-Burn)**.

## Current issues
### Bugs
See current bugs at: [Slimcoin Issues](https://github.com/slimcoin-project/Slimcoin/issues) 

Although the client is usable (after some very severe bugs have fixed), there are some annoying bugs still. The most severe one is that the Linux client (all versions) and the v0.4 Windows client get stuck on some blocks when syncing the first time. The Windows client 0.3.2 (based on Peercoin 0.3) does not have this problem, even under Wine. There are also minor issues like a freeze of the Windows 0.3.2 GUI after some time.

**Note:** With Version 0.5 the Linux client sync bug has been reported to have been improved, if not fixed. Testing is going on.

### Code update

It is also worth mentioning that the codebase is still based on Bitcoin 0.6 - like Peercoin 0.5. That means that many improvements from newer Bitcoin releases did'nt "make it" still to the Slimcoin code. A code update would be very fine.

To make the transition more easy, possibly Slimcoin will benefit from the newest Peercoin version (PPC 0.6) based on the Bitcoin 0.8 code. A possibility to accelerate this issue is to take a peercoin-based coin that has already updated to a newer codebase, for example, NAVCoin (based on Bitcoin v0.13) or Emercoin (based on Bitcoin v0.10).

### BIP 65 (OP_CHECKLOCKTIMEVERIFY)

BIP 65 allows transaction outputs to be locked for some time. This is important for techniques like the Lightning Network and Atomic Swaps. It was introduced in Bitcoin 0.11, so it's not present at Slimcoin, but would be a nice addition.

Peercoin 0.6 includes a backport of this feature, so it could be used as a base.

### Features in development

There is work in progress in the following areas:
* watch-only addresses
* distributed publishing of websites (Web2Web) and linked data (RDF and similar technologies).
* ACME block explorer (working development version available, but according to its main developer still needs some substantial improvement)

### Feature requests / Improvement proposals

If you have an idea to improve Slimcoin, add your proposed feature or improvement to the [Proposals](Proposals) page.

Nothing can be guaranteed to be added, but you can rise the probabilities if you provide details for implementations and tentative code.

### Long-term development decisions

There has been a discussion if the PoS algorithm should be abandoned and Slimcoin being converted in a more simple, hybrid PoW/PoB coin. This discussion has not refloated in the past years and so, for now, can be considered archived.

**Advantages of abandoning PoS**
* No need to maintain the PoS code.
* Possibly the PoS code is the reason for some bugs.
* PoB, like PoS, is a energy-saving mechanism. Some think the two algorithms are redundant because of this fact.

**Disadvantages of abandoning PoS**

* Three algorithms (PoW, PoS and PoW) make the game theory behind Slimcoin more complex. That means that there is no single group of investors that benefit disproportionately from the block rewards (like the miners in Bitcoin and the "forgers" in NXT), but there instead are three groups: miners, "holders" (or "stakers") and "burners". This avoids centralization on a single group.
* PoS allows non-technical users a simple "saving" strategy, with chances to get rewards without having to take the risks of Proof of Burn.
* The security model of Slimcoin is based actually mainly on the PoS algorithm. So PoW would have to be re-implemented.(This is NOT true anymore, it was true for the first version based on Peercoin's consensus algorithm, but now Slimcoin uses a modified Novacoin algorithm which combines PoW and PoS for security)