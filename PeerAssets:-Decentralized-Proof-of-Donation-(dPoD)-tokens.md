**Note: This protocol is currently (mid-2023) in BETA state; meaning that its specs and the transaction format have been stabilized.**


***


**Decentralized Proof of Donation tokens** (**dPoD tokens**), is the underlying technology of a token protocol for trustlessly distributed tokens which are distributed to donors which fund projects. It allows users to allocate funds for donations and vote to which beneficiaries they will be spent. It has similarities with an investment community.

# Abstract

The Protocol describes a token based on a modification of [PeerAssets](https://peerassets.github.io), which is distributed in consecutive rounds to donors who send funds to the address of a project voted by the token holders as eligible.

# Other characteristics

* Token and voting process are trustless:
  * No central management of any funds
  * Once created the rules of the token cannot be changed (with the exception of a swap)

* The token should be potentially chain-agnostic (that means, that in the future, holders of coins from other chains should also be allowed to get tokens). This is still not implemented in PeerAssets, but the protocol will be built with the less possible obstacles to future PeerAssets extensions which allow a transfer between chains.

# Terminology

We will use the following names for the entities in this token.

* **Deck**: A PeerAssets Token system created with this mechanism, with a specific set of rules. This doesn't refer to the individual token unit, but to all tokens of a specific type. (The term is taken from PeerAssets)
* **Token Unit**: One minimal unit of a specific Token which cannot be divided further into fractions. Equivalent to the *satoshi* in Bitcoin.
* **Token Holder**: Addresses holding at least one Token Unit.
* **Voter**: Token Holders who vote in a specific Voting Event.
* **Deck Issuer**: The address/key from the person who has created the Deck. Issuers can only issue a specific Deck one time and specify the rules of it. They don't have control over Token Units, and they don't have the right to modify rules after the token is created.
* **Proposer**: The address/key from a project which wants to be funded by the PoD mechanism.
* **Donor**: Donors are addresses/keys belonging to people who have donated to a specific Proposer via the PoD mechanism.
* **Potential Donor**: Potential Donors are addresses/keys belonging to people who have set up a *Donation Address*.
* **Donor Address**: An address created by Potential Donors containing the funds they want to spend to a Proposer.
* **Donation State**: The whole transaction chain which leads to a single donation, containing a Signalling or Reserve transaction, a Locking Transaction or Donation Contract (in the first 4 rounds) and a Donation Release Transaction.
* **Token Distribution**: A regular event where a number of Token Units, defined by the Deck Issuer in the initial rules, is being distributed to the Donors of the Proposer's projects voted positively in the last Distribution Period.
* **Distribution Period**: A fixed interval of blocks, defined by the Deck Issuer in the initial rules, where one Token Distribution takes place. Also called **epoch**.
* **Special Distribution Period**: The first Distribution Periods, where holders of another token can also vote.
* **Slot**: The maximum *proportion* of the distributed tokens a Donor can get in a Distribution Period. This number is a proportion of the total Token Units which will be distributed if a specific Proposer is voted positively. Slots are distributed in two phases with four rounds each.
* **Slot Allocation Period**: A fixed interval of blocks, defined by the Proposer, which corresponds to the length of each round in the Slot allocation.
* **Signalling Transaction**: A special marked transaction carried out to signal interest to donate a freely chosable amount of coins. These transactions have to be carried out before the donation occurs.
* **Donation Contract**: A time-locked Contract which incentives the Donor to really fulfill his signalled donations. The Potential Donor locks the amount he wants to donate until the end of the distribution period via [CheckLockTimeVerify](https://bitcoinmagazine.com/articles/checklocktimeverify-or-how-a-time-lock-patch-will-boost-bitcoin-s-potential-1446658530). The donation is released in the final period. The reason for the Donation Contract is to ensure that the funds stay reserved for the donation with the highest degree of commitment possible, which shows the Proposer there are real funds potentially ready to cover his work.
* **Locking Transaction**: A transaction containing a Donation Contract.
* **Donation Release Transaction**: A transaction which "releases" a donation to the Proposer. Can unlock a Locking Transaction / Donation Contract or be directly transferred as a Direct Donation Transaction.
* **Direct Donation Transaction**: The Donors participating in the Final Slot Allocation Round will be donating directly with a standard (but *marked*) transaction, as in the final round the Donation Contract isn't necessary.
* **Reserve Transaction**: If the slot a Donor received is smaller than the signalled funds and the Donor locks (initial phase) the slot amount with a Donation Contract or donates it with a Direct Donation Transaction (final phase), the remaining funds coming from the Signalling Transaction are considered for the next round if this round is a round with priority for earlier donors (round 2, 3, 5 and 6). The Donation Contract (locking transaction) or the Direct Donation Transaction, for this purpose, are treated like Signalling Transactions; they are called reserve transactions. Any Locking/Donation transaction in these rounds which locks/donates at least 95% of the signalled funds is considered a Reserve Transaction.

# Basic workflow

## Deck Issuance

The Deck Issuer can issue a Deck at any time at the cost of just the transaction fees involved. He must specify:

* The length of the Distribution Period, in hundreds of blocks.
* The number of tokens created in each Distribution Period.
* Optional: The deck (ID) of a Token used for voting in the first Special Distribution Periods.
* Optional: The number of Special Distribution Periods.
* Optional: The minimal threshold for a Proposer to get voted positively. If specified, it applies to both voting rounds.
* Optional: Swap data. This allows swaps between different versions of the token. The exact form is still to be defined (it will probably include: block hash (or number?) of the snapshot, number of "pre-mined" Token Units to be distributed.)

Note: All pre-mined Token Units in a swap event have to be defined in the Deck Issuance Transaction. A *late premine* isn't possible in this kind of token, as this would imply trust in the Deck Issuer.

## Swap Transaction (optional)

The Swap Transaction is a transaction where the Deck Issuer can distribute tokens to the holders of another token. The exact format is still to be defined. The Swap Transaction is preferrably being carried out only shortly after the Deck Issuance.

## Special Distribution Periods (SDP)

The first distribution periods, after a deck was issued, have some special characteristics. In the first round, there are still no holders of Token Units. So the Deck Issuer has to specify the Deck ID of another existing token deck, called here *SDP Voting Token*, whose holders can vote in the first rounds. All kinds of PeerAssets tokens, including [AT tokens](./Address-Tracker-Tokens) (e.g. Proof of Burn tokens) can be used as SDP tokens.

The number of the Special Distribution Periods is specified by the Deck Issuer. In Token projects with an ambitious scope, it's advisable that this number is greater than 1, to make it more difficult for whales to control the voting process. A number between 10 and 30 may be ideal for a token supported by large parts of the community.

The voting weight of the SP Voting Token decreases in a proportional fashion, each time there is a valid Final Vote for a Proposal, so there was an effective distribution of tokens. After half of the Special Distribution Periods (if there was a successful Final Vote in each) the SP Voting Token retains only half of the total voting weight. Thus, the total number of Special Distribution Periods varies according to the success of the Proposals.

## Donation process

The distribution process is divided into *Distribution Periods*. In each period, a limited number of Token Units is released.

**Note:** All transactions that are shown as *marked* transfer the minimum amount of funds of a transaction (0.01 SLM) to the [P2TH](https://github.com/peercoin/P2TH) address of the Deck. This allows them to be consulted fastly.

### 1. Proposal submission

Interested projects (*Proposers*) can pledge for funds via a special marked *Proposal Transaction*. They specify:
  * **Time To Completion:** The number of Distribution Periods they think they need to complete their work.
  * **Requested Amount:** The number of SLM they need.
  * Length of the Slot Allocation Period, in blocks.
  * Optional: The address which should be funded. (Default: address of the first input used in this transaction.)

### 2. Selection Vote

At this phase the token holders (see "Who can vote") are voting for the Proposer's projects. They can vote for **Yes** or **No**. Votes of token holders who didn't vote are not counted as negative.
  * Optional: The Issuer can specify a threshold of the minimal voting weight. If there is no threshold, any Proposer where there are more positive than negative votes is selected.

### 3. Initial Slot Allocation

People who want to participate in the token distribution process of a Proposer (*Potential Donors*) must initially move the funds they wish to donate with a *marked* transaction to a *Donation Address*. This is called **Signalling**. A donation address can be used **only once per phase** for each Proposal (once in the initial and once in the final slot allocation phase).

(Note: The Donors and the Voters informal signalling of interest can and should occur before the Selection Vote (e.g. on forums), but doesn't need to involve on-chain transactions). 

Slots are distributed in four rounds. The Slot is assigned to a Potential Donor according to the proportion of SLM he signalled in comparison to the Requested Amount. In each round, to claim the Slot, the Potential Donor must create a *marked* Donation Contract, timelocking the funds at least until the last block of the Distribution Period the Proposer has defined for the termination of the work.

* **Round 1**: A preliminary Slot Allocation is done according to the number of SLM that every Potential Donor who participated in Signalling (see above) has sent to a Donation Address, in relation to the total funds required by the Proposer. If the number of signalled funds exceeds the required funds, to fill the Slot completely, the Potential Donors will only need to timelock the part of their funds which correspond to the proportion of the total SLM required.

* **Round 2**: If after the Round 1 there are any unclaimed Slots left, the Potential Donors who participated in Round 1 and have created a Donation Contract filling **at least 95%** of their slot, can participate in this round either 1) with an output of the Donation Contract that was not used for the donation, or 2) with additional funds signalled from the Donation Address from round 1 with a *marked* Signalling transaction to another address which will become a Donation address for this round.

    The slots are distributed independently for groups 1) and 2). The first group -- the so-called *reserve transactions* -- the system grants a **higher priority**, to ensure the round 1 potential Donors can allocate the maximal possible proportion of the funds they signalled without having to signal funds again. This means that if the first group fills all slots, the second group won't be able to participate in this round.
  
* **Round 3**: If there are still unclaimed or not fully filled Slots left, the Round 2 is repeated. Only Potential Donors who have participated in both round 1 and 2 and have created a Donation Contract filling 95% of both of their slots will participate in round 3.

* **Round 4**: If there are still unclaimed slots left, Round 4 opens to all interested Potential Donors again. It is a first-come-first-serve round of two phases:
  * Pḧase 1: The interested Potential Donors signal the funds they want to donate, transferring them with a marked transaction to a Donation Address until a deadline.
  * Phase 2: The first Potential Donors whose transaction was included in a block, can claim a slot creating the Donation Contract, until the slots are full. If one slot isn't filled, its tokens are assigned to the next donor who has signalled.

**Note:** If there are conflicting transactions of the same type and same donor address in the same round, then the priority is: the highest priority is for a transaction spending funds from a transaction of the same donation "chain" (called Donation State in the protocol) and if no transaction of this kind exists, then the first valid transaction of the correct type counts (sorted by block height and position inside the block).

### 4. Working period and Proposal Modification

The Proposer now decides, according to the timelocked funds, if to start working on that conditions. If not, then it's advisable that the Voters vote for No in the second voting round.

**Proposal Modification** (Optional): If the Proposer wants to extend the Time To Completion or to change the Requested Amount needed (e.g. if the price of SLM moved drastically up or downside), they can issue another Proposal Transaction before the *start* of the Distribution Period they mentioned in their last Proposal Transaction with their Time To Completion entry. This must be done from the same address of the first Proposal Transaction to avoid losing the positive Selection Vote outcome.

**Note**: Only the last Proposal Modification is taken into account for the remaining process.

If the Requested Amount is changed in a Proposal Modification, then the proportion of the funds the Potential Donors have timelocked in comparison to the Requested Amount is changed, and thus the Slots are modified by a **Modification Factor** which is obtained dividing the initial Requested Amount by the new one. For example, if the Requested Amount was divided by two, then the Slot of each donor is also halved.

This has the following consequences:

  * If the SLM amount proposed in the last Proposal Transaction is higher than initially, then the Potential Donors who have timelocked their transaction in the Initial Slot Allocation will have to increase the final donation amount to get the full amount of tokens according to their Slot. They can do this with a Direct Donation Transaction with the missing funds for a full completion, after the Confirmation Vote and before the Final Slot Allocation, a new Donation Contract is not needed.
  * If the amount is lower, then the Donors will have to send less than the amount in their Donation Contract to fill their Slot. In this case they can use a Direct Donation Transaction for the full donation amount.
  * In both cases, the remaining Slots and parts of Slots which are not completely filled, become distributed in the Final Slot Allocation Phase.

### 5. Confirmation Vote

Within the Distribution Period specified by the Proposer in the Time To Completion entry of his last Proposal Transaction, a second vote takes place, to determine if the project has fulfilled the expectations.<!-- In this vote, the Token Holders can re-use the Vote they emitted in the first Voting Round, so they only are forced to vote again if they changed their mind. (This has been proven complicated to implement because of possible transfers of the token between round 1 and 2.)-->
  * If the result is Yes, the Donors can receive the reserved amount of Token Units once they can prove they sent the SLM to the Proposer.
  * If the result is No, the process is abandoned and the funds can be used again by the Potential Donors.

### 6. Token Allocation

If there is more than one Proposer with a positive Confirmation Vote in this Distribution Period, then the Token Units corresponding to the Distribution Period are divided between the projects. The proportion of each project corresponds to the requested SLM in the last Proposal Transaction.

### 7. Donation Release

The Donors have to release their donations definitively to the Proposer to be able to claim the Token Units corresponding to their slot.

### 8. Final Slot Allocation

In this phase, if the donations do still not cover the amount of funds the Proposer requested, the remaining slots are redistributed. It has four rounds. The main difference to the Initial Slot Allocation is that donors who want to claim a slot have to directly transfer the funds, via a Direct Donation Transaction.

* **Round 1**: Only the Donors who have completed the Donation and filled their slot completely are admitted. The round has some similarities to round 2 and 3 of the initial phase; the following methods exist to participate for Donors:
   1) Donate one of the additional outputs of a Direct Donation Transaction or a Donation Contract from phase 1.<!-- re-check first point! -->
   2) Signal funds from the Donation Address of the original donation to another address which becomes another Donation Address.

* **Round 2**: Those first-round donors that have fully filled their slot during the Round 1 and sent the SLM already to the Proposer, can specify a second output in this transaction, which would have top priority for this round, or signal additional funds (similar to round 2 and 3 of Initial phase).

* **Round 3**: Equal priority for all donors, the slots left are distributed among those who signal available funds in this round, like in round 1 of the Initial Allocation. (Obviously first-stage donors can also participate in this round, if they still want to donate more).

* **Round 4**: First-come-first-serve. Like in Round 4 of the Initial Slot Allocation, in two phases, with a signalling phase. The Donation Contract is replaced by a Direct Donation Transaction.

### 9. Proposer Token Allocation

If there are slots not filled at the end of round 4 of the Final Slot Allocation, the remaining Token Units can be claimed by the Proposer.