# Proof of Donation Alpha Documentation

(work in progress ... not finished yet! To participate in the tests better read the [Alpha Tests documentation](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens-Alpha-Tests) which is updated more frequently.)

# Installation

## Requirements

To run the PoD alpha you need:

 * Python 3.6 or higher
 * Git (not mandatory, but makes things easier)
 * Pip
 * Peercoin client 0.9 or higher (command line version)
 * some additions

## Installation

The PoD alpha has two components, which need to be installed separately: *pypeerassets* and *pacli*. pypeerassets is the base software, while pacli is a command line interface.

First **choose a directory/folder** to install both components. With pip (in some systems pip3) you can make sure that your system recognizes them as part of the python path, that means that you can launch it from any folder.

Then go to the folder and type the following in the command line:

`git clone https://github.com/d5000/pypeerassets.git`

`cd pypeerassets`

`git checkout at`

`cd at`

`pip install .`

Go back to the base folder. To install pacli type:

`git clone https://github.com/d5000/pacli.git`

`cd pacli`

`git checkout at`

`cd at`

`pip install .`

# Creating a Proof of Donation Token

You can create a new token with the following code:

`pacli deck dt_spawn NAME DP_LENGTH DP_QUANTITY MIN_VOTE [ --sdp_periods PERIODS --sdp_deck DECK --number_of_decimals NUMBER_OF_DECIMALS --sign --send ]`

Mandatory:

* NAME - name of the token
* DP_LENGTH - length of the distribution period, in blocks.
* DP_QUANTITY - number of tokens which can be issued each distribution period.
* MIN_VOTE - minimal percentage of the token holders who must vote positively for a Proposal. Can be 0.

Optional:

* PERIODS - Number of Special Distribution Periods.
* DECK - Deck ID of the token whose holders are enabled to vote in the Special Distribution Periods.
* NUMBER OF DECIMALS - the precision of the token in numbers of decimals (e.g. if the amount is 2, then the minimum token amount is 0.01).

--sign and --send are used to really create the transaction which creates the token. It is advisable to do first a "dry run" without these flags.

# Show decks and proposals

`pacli deck dt_list`

lists all decks which are following the DT (i.e. Proof-of-Donation) protocol. Note that possible SDP Voting tokens will not be shown here.

`pacli deck find DECK_NAME`

If you know the deck name (e.g. **PoDTestToken310121** for the test token of January/February 2021), then you can get the Deck ID and some other data with this command.

`pacli proposal list DECK_ID`

lists all proposals which are currently known, by the TXID of the first proposal transaction which is also the ID of the proposal. They are listed according to the period they're currently in (voting, donation, working, slot distribution periods etc.). All periods have also a code attacked to it (from A to G and a number), this is to facilitate interchange with other applications (the codes may change).

`pacli proposal current_period PROPOSAL_TXID`

shows only the period the proposal with the specified PROPOSAL_TXID is in.

# The steps of the donation process

## Create Proposal

`pacli transaction dt_create_proposal DECK_ID REQ_AMOUNT PERIODS [ --slot_allocation_duration DURATION first_ptx PTX change_address ADDRESS --sign --send]`

Mandatory:

* DECK_ID: ID (transaction id) of the token deck.
* REQ_AMOUNT: Amount of coins requested for the work.
* PERIODS: Distribution periods until the delivery of the work.

Optional:

* DURATION: Blocks used for each round of the slot allocation.
* PTX: If this is a modification of a previous proposal, indicate the PTX of the first proposal transaction here.
* CHANGE: Change address (default: address used to send).

## Voting

`pacli transaction dt_vote PROPOSAL_TXID VOTE [ --change CHANGE --sign --send --confirm]`

Mandatory:

* PROPOSAL_TXID: Transaction ID of the proposal to donate to.
* VOTE: positive ("yes") or negative ("no").

Optional:

* CHANGE: Change address (default: address used to send).

--confirm waits until the voting transaction got confirmed.

## Show current voting state.

`pacli proposal dt_get_votes PROPOSAL_TXID [PHASE]`

Mandatory:

* PROPOSAL_TXID: Transaction ID of the proposal to donate to.

Optional:

* PHASE: Voting round 0 or 1.

## Signalling

`pacli transaction dt_signal_funds DECK_ID PROPOSAL_TXID AMOUNT ADDRESS [ --change_address CHANGE --sign --send ]`

Mandatory:

* DECK_ID: ID (transaction id) of the token deck.
* PROPOSAL_TXID: Transaction ID of the proposal to signal for.
* AMOUNT: Amount in coins to signal.
* ADDRESS: The Donation Address where the coins should be transferred. This must be an address the donor controls.

Optional:

* CHANGE: Change address (default: address used to send).

## Locking donation

NOTE: Still not fully implemented in the current alpha.

`pacli transaction dt_lock_funds DECK_ID PROPOSAL_TXID AMOUNT [ --change_address CHANGE --sign --send ]`

Mandatory:

* DECK_ID: ID (transaction id) of the token deck.
* PROPOSAL_TXID: Transaction ID of the proposal to donate to.
* AMOUNT: Amount of coins to lock.

Optional:

* CHANGE: Change address (default: address used to send). This address can be used to signal funds for the next round.

## Donation and Donation Release

`pacli transaction dt_donate_funds DECK_ID PROPOSAL_TXID AMOUNT [ --change_address CHANGE --sign --send ]`

Mandatory:

* DECK_ID: ID (transaction id) of the token deck.
* PROPOSAL_TXID: Transaction ID of the proposal to donate to.
* AMOUNT: Amount of coins to donate.

Optional:

* CHANGE: Change address (default: address used to send). This address can be used to signal funds for the next round.

## Issuing the tokens.

`pacli card dt_issue DECK_ID DONATION_TXID [ --move_txid MOVE_TXID --receiver RECEIVER --amount AMOUNT --verify --sign --send ]`

Mandatory:

* DECK_ID: ID (transaction id) of the token deck.
* DONATION_TXID: Transaction ID of the donation.
* AMOUNT: List of the amounts sent to each receiver. The sum of the amounts must correspond to the slot.

Optional:

* RECEIVER: List of the receivers of the tokens. If this is not given, then the address of the first input of this transaction is used as the only receiver.
* MOVE_TXID: If the donation transaction was time/hashlocked, this is the TXID of the Proposer moving it to his own address.
