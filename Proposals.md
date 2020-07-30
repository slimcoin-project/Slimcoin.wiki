In this section of the wiki, you can **propose new features and improvements**.

# How to submit a proposal

First, you must register at Github, if you haven't. 

Then, simply add a new paragraph with a title (create the second-range heading with *##* at the beginning) describing it, in the category where it belongs. Add a description, try to present it in the most detailed way possible. Add your username to the title and, if you want, add a way to communicate with you after the description.

If your proposal section is large (for example, if you already wrote code or a detailed implementation), you can create a sub-page of this page (create a page with the title *Proposal: YourProposal*) and link to it here.

It is under evaluation if and how proposals could get a SIP (Slimcoin Improvement Proposal) number, like in Bitcoin's [BIP mechanism](https://github.com/bitcoin/bips).

# 1. Protocol improvements

This section covers all proposals that touch the basic protocol and don't depend on the implementation (e.g. the specific client). Examples: Consensus mechanism (changes in PoW, PoS or PoB and basic rules like block size), networking, cryptographic enhancements (like Schnorr signatures), new Script opcodes.

See also: Hardfork wishlist

# 2. Interface & GUI improvements

Here you can add proposals that add new usability features for the graphical client (slimcoin-qt) or for the headless CLI client (slimcoind), for example interface design, new graphical features etc.

## Add info about minted coins. (aIA78, aIA at bitcointalk.org). 
It could be a counter of "Mint by Burn" coins in "Overview" tab and a percent in order to verify the long term ROI of burned coins. In the same way, something similar for "Mint by Stake".

## Mining Info (mawaway)
Add a verbose way (more verbose than getmininginfo) to know if you are mining with the wallet. It is currently hard to know whether you truly are mining or not.

# 3. Other software features

Other features of the Slimcoin reference implementation (slimcoind & slimcoin-qt) that do not fit in one of the two basic categories.

## Proof of Burn based tokens (d5000)

Proof of Burn based tokens are a kind of tokens whose supply depends on the number of burnt coins - each PoB participant gets the same quantity of tokens than the burnt coins.

Draft: [Proof of Burn based tokens](https://github.com/slimcoin-project/Slimcoin/wiki/Proposal:-Proof-of-Burn-based-tokens)

# 4. Other software

Proposals for other Slimcoin-related software than the reference implementation: Alternative & mobile clients, block explorers, e-commerce solutions, distributed publishing software, key generators, wallet tools and so on.

# 5. Community, Communication & Outreach

Here you can include proposals for the [project website](https://slimcoin.info) and for everything related to community discussion & communications (forums, chat, social media) and outreach (communication with external organizations, businesses and media, logos, communication & marketing strategies ...).

# 6. Other

All proposals that don't fit in one of the above categories (long term goals, use cases ...).