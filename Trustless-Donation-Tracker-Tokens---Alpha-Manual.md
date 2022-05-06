# Proof of Donation Alpha Documentation

# Table of Contents

* [Installation](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#installation) (requirements and procedure)
* [Updating pypeerassets or pacli](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#update-pypeerassets-or-pacli)
* [Configuration and initialization](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#configuration-and-initialization) (basic configs, initializing deck, and creating/importing addresses)
* [Decks and Proposals](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#decks-and-proposals) (creating and list tokens and proposals)
* [Transactions](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#transactions): (voting and donations)
* [Other useful commands](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#other-useful-commands)

# Installation

## Requirements

To run the PoD alpha you need:

 * Python 3.6 or higher
 * Git (not mandatory, but makes things easier)
 * Pip (package installer for Python 3, highly recommended)
 * Slimcoin client 0.5 or higher (command line version)
 * some Python requirements which are automatically installed by pip.

## Download and install dependencies

1) If you don't have, make sure you have **Python 3.6+** and **pip** (version 3, also called pip3) installed, and also **git** for the installation method provided here. The last version was tested with Python 3.9. Python versions earlier than 3.6 could possibly not work because they treat dictionaries - a data structure used extensively in the code - differently.

Optional, for a comfort function also **gnome_keyring** is needed on Linux systems.

2) Download Slimcoin 0.6, start it and sync the testnet (should be ready in few hours)

## Pypeerassets and Pacli

If you already have these two packages on your computer because you participated in the Peercoin alpha tests, please go to the section **[Configure PeerAssets for Slimcoin](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual/#configure-peerassets-for-slimcoin)**.

1) Select a path where you want to install the pypeerassets/pacli software and change to it.

       cd /path/to/installation

2) Download the **slm_exp** branch of pypeerassets here and install it with pip3:

       git clone https://github.com/d5000/pypeerassets.git
       cd pypeerassets
       git checkout slm_exp
       pip3 install .

3) Download the **slm_exp** branch of pacli here:

       git clone https://github.com/d5000/pacli.git
       cd pacli
       git checkout slm_exp

4) Pacli unfortunately needs an additional step **before** you can install it with pip3. Go to the path you installed it, change to the **pacli** folder. Search for the file **default_conf.py** and open it with a text editor. Search for the following two lines:

        "rpcuser" : "USER",
        "rpcpassword" : "PASSWORD",

	 To enter the correct values, open your Slimcoin configuration file (**slimcoin-testnet.conf**). Replace "USER" with the "rpcuser" value in the slimcoin-testnet.conf file, and "PASSWORD" with the "rpcpassword" value. You should also confirm that the "rpcport" value is correct (default: 41685).

	 If you don't have a slimcoin-testnet.conf file (this can happen if you never used Slimcoin as a daemon, but slimcoind will always complain about it!), create one in the Slimcoin configuration directory (~/.slimcoin on Unix systems, %APPDATA%\SLIMcoin (or Slimcoin) on Windows) and enter an arbitrary rpcuser and rpcpassword value there (can be almost anything, only some special characters will not work so better use letters and numbers).

5) Now you can install pacli with pip3:

       cd /path/to/pacli
       pip install .

	 Note: The "period" symbol (.) is mandatory. Also, you **must** install pypeerassets before pacli. Otherwise pacli will install "vanilla" pypeerassets from a public repository, which doesn't support the token type we're testing, and will lead to all sorts of errors.

6) You can use pacli now in the following way, while Slimcoin Testnet is running:

       pacli command_category command

	 The command categories are **config, deck, address, transaction, card, proposal, and donation**. See below for some examples. You can use **--help** after each category to get some basic help.

## Update pypeerassets or pacli

If there is a new version of pypeerassets or pacli available (will be announced on Discord and on the top of this page) you should use it as it very likely fixes important bugs. Proceed in the following way to update:

1. Go to the folder where you installed pacli or pypeerassets and enter the following command to update to the newest version (if an error gets thrown you're most likely not in the correct folder):

       git pull --ff-only

2. Now you must install the new version again with pip/pip3.

       pip3 install --upgrade .

**IMPORTANT**: Always when you upgrade both packages, you should upgrade first pypeerassets and then pacli.

## Configure PeerAssets for Slimcoin

This section is for those who have already used Pacli with Peercoin. You don't need to uninstall and install Pacli again, but some configuration is needed.

1. Enter the directory where pypeerassets is installed.

       git pull --ff-only
       git checkout slm_exp
       pip3 install --upgrade .

2. Repeat the exact same steps with pacli.

3. Now search for the **pacli.conf** file, the main configuration file for Pacli. On Linux, it's most likely in the **.config/pacli** directory of your home directory.

4. Make a backup of this file. Then open the original with a text editor.

5. Change the values for "network", "provider", and "rpcport" to the following ones:

       network = tslm
       provider = slm_rpcnode
       rpcport = 41685

   41685 is the standard RPC port. If you have changed your RPC port in the Slimcoin (Testnet) configuration file (see below) then you must use the one you configured.

6. Open your Slimcoin testnet configuration file. If you followed the Testnet guide it should be in the Slimcoin configuration directory (e.g. .slimcoin under Unix/Linux) on **slimcoin-testnet.conf**

7. Change the values of "rpcuser" and "rpcpassword" in pacli.conf to the values you found in slimcoin-testnet.conf.

The node should now be able to connect to your Slimcoin client.

# Configuration and initialization
## Create and import addresses into Pacli

Once everything is installed, the first thing you have to do is to create addresses which you will use with the PoD token. This include addresses used for creating proposals, voting, donating/locking, and signalling.

**NOTE:** This procedure exposes private keys! It is highly recommended to only use these commands on Testnets with "play money" until the software is more stable and was thoroughly tested also for security issues.

### New procedure: pacli address fresh

For new addresses there is the new **fresh** command (the easiest way to create a new one):

    pacli address fresh LABEL --show

LABEL is a "name" you assign to the address. The command works with the Slimcoin client commands, so the new addresses are already saved in your wallet, so no importing or exporting is necessary. --show shows the address, while without it no printout will be given so it can be used in scripts.

### Manual import of addresses from wallet

If you want to use an already created address from an existing Slimcoin wallet, you need to use the following procedure. First export the address from Slimcoin:

    slimcoind dumpprivkey ADDRESS

Then import it into pacli with the following command (chose a LABEL you can easily remember, e.g. "voting") :

    pacli address new_privkey --key=PRIVATEKEY --wif --label=LABEL

Set the new KEY_ID as your main key:

    pacli address set_main LABEL --backup=BACKUP_KEY

## Showing main address and change it

In Pacli, at any time you will have a main address from where you will conduct all transactions. You can always see your current main Pacli address with the following code:

    pacli address show

To see the balance in testnet SLM, type:

    pacli address balance

You can always change to another address with an existing label ("name") with the set_main command. If you already have created a label for the current address, or created it using the *fresh* command, you can type:

    pacli address set_main LABEL

If you didn't create a label for the current address, use:

    pacli address set_main LABEL --backup=LABEL_FOR_CURRENT_ADDRESS

## Initialize deck

Before you use the PoD tokens functions, each time you use a new PoD deck, you will need to initialize it:

    pacli deck dt_init DECK_ID

This imports relevant addresses into your Slimcoin wallet: all [P2TH](https://github.com/peercoin/P2TH) addresses from the Proof of Donation Token deck and one from the Voting Token deck. **This step is important**, otherwise it's likely you get a lot of strange errors. It needs to be done only once per deck.

It is possible that you have to restart your Slimcoin client for these changes to take effect due to a bug in the client. If you get any strange errors, restart it with:

    slimcoind -conf=slimcoin-testnet.conf -rescan

# Decks and Proposals
## Creating a Proof of Donation Token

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

NOTE: The absolute minimum for the distribution period (DP_LENGTH) is 26 blocks. Inside a distribution period, proposals need to "accommodate" 4 rounds of signalling/donation rounds (which last at least 2 blocks each, better more), one voting round (equivalent ot 4 signalling/donation rounds), a security period (at least 2 blocks) and, in the second round, a donation release period of at least 8 blocks.

## Show decks and proposals

`pacli deck dt_list`

lists all decks which are following the DT (i.e. Proof-of-Donation) protocol. Note that SDP Voting tokens will not be shown here, because they follow the regular PeerAssets protocol.

`pacli deck find DECK_NAME`

If you know the deck name, then you can get the Deck ID and some other data with this command.

`pacli proposal list DECK_ID`

lists all proposals which are currently known for the specified deck, by the TXID of the first proposal transaction which is also the ID of the proposal. They are listed according to the period they're currently in (voting, donation, working, slot distribution periods etc.). All periods have also a code attached to it (from A to G and a number), this is to facilitate data exchange with other applications (the codes may change, so don't rely on them).

`pacli proposal current_period PROPOSAL_TXID`

shows only the period the proposal with the specified PROPOSAL_TXID is in.

# The steps of the donation process

## Create Proposal

You can create a Proposal at any time with the following command:

`pacli proposal create DECK_ID REQ_AMOUNT PERIODS [ --slot_allocation_duration DURATION first_ptx PTX change_address ADDRESS --sign --send]`

Mandatory:

* DECK_ID: ID (transaction id) of the token deck.
* REQ_AMOUNT: Amount of coins requested for the work.
* PERIODS: Number of distribution periods until the delivery of the work (Time To Completion).

Optional:

* DURATION: Blocks used for each round of the slot allocation, where donors can signal, lock and donate funds. Basic unit for all other periods of the Proposal Lifecycle (see below).
* PTX: If this is a modification of a previous proposal, indicate the Proposal TXID of the first proposal transaction here.
* CHANGE: Change address (default: address used to send).

NOTE: The **slot_allocation_duration** value's absolute minimum is 2 blocks. It ist the **basic unit** of all periods of the Proposal Lifecycle, we call it ''unit'' in the following paragraphs. For ambitious Proposals it should be at least the equivalent of two days (in Slimcoin there are aproximately 960 blocks per day), so the donors are not restricted by their timezone. It determinates the following lengths of periods:
* Slot allocation period - 1 unit each period, 4 units total per epoch. In both the distribution period after the Proposal's submission and the period after the "working period" has ended, there are 4 slot allocation rounds, divided in a signalling and a locking/donation phase.
* Voting period - 4 units. It is equivalent to a whole donation/signalling phase.
* Release period - 4 units. Only used in the final distribution period of the Proposal Lifecycle. This is the moment when the donors have time to release the donations - i.e. effectively donating to the Proposers.
* Security period - 1/2 (half) unit, but at least 2 blocks. It is placed before the voting period. The reason for this period is to prevent problems in the case of block reorganizations.

# Transactions

There are four types of transactions commonly used: Voting, Signalling, Locking and Donation transactions.

* Voting transactions submit a positive or negative votes for a Proposal. The vote is weighted by the amount of voting tokens you own.
* Signalling transactions show the network how many coins you are willing to donate.
* Locking transactions lock the amount destinated for the donation until the end of the working phase of the Proposal.
* Donation transactions release the donation, they are transferred to the Proposer's address.

For a more exhaustive explanation see [the Alpha Test description](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens-Alpha-Tests#the-proposal-lifecycle-step-by-step) or the [PoD token description](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens) for an in-depth description.

## Pre-planning transactions (with --wait, --check_round and --check_phase)

All transactions have to be confirmed to the blockchain at the specific block heights of the periods of the Proposal. To avoid problems with that requirement it is possible to enter transactions previously and they will be broadcasted when the correct period starts. You must keep your terminal open and the computer running (and connected to the Internet) for that.

The **--wait** option is available for all transaction types (voting, signalling, locking and donation). It waits until the next suitable round for the transaction is reached. For example, if we want to conduct a Signalling Transaction but we are still in the voting phase, it will broadcast the transaction when it would be included in the first block of the first signalling round.

**--check_round** allows to fine-tune this specifying an exact round where the transaction will be broadcasted. For example, if you want to donate in round 6 but you are in round 4 then it will wait for the first block of round 6. If you only included --wait in this case, it would be broadcasted in round 5. This is useful above all for locking and donation transactions: you must always lock/donate in the exact round you have signalled the funds.

**--check_phase** does the same for voting transactions. It is actually less useful as there are only two voting phases, so most of the time simply entering --wait is better.

Both --check_round and --check_phase have to be entered additionally to --wait. Otherwise, if the period has not been reached the transaction will simply abort.

Take into account that for the transactions to actually be signed and broadcasted you **always must** include the **--sign --send** options. This is a security measure to avoid unwanted transactions.

## Voting

`pacli proposal vote PROPOSAL_ID VOTE [ --change_address CHANGE_ADDRESS --confirm --wait --check_phase=PHASE] [--sign --send]`

Mandatory for dry run and to actually send the vote:

* PROPOSAL_ID: Transaction ID of the proposal to donate to.
* VOTE: positive ("yes") or negative ("no").

Mandatory to actually send the vote (see above):

* --sign: sign voting transaction
* --send: broadcast voting transaction 

Optional:

* CHANGE_ADDRESS: Change address for the coins remaining from the transaction. Take into account that voting transactions only consume fees (P2TH and transaction fee). If not given, the address from where the voting TX was conducted, is used.

--confirm waits until the voting transaction got confirmed.

## Show current voting state.

`pacli proposal get_votes PROPOSAL_ID`

Mandatory:

* PROPOSAL_ID: Transaction ID of the proposal transaction to donate to.

## Signalling

`pacli donation signal PROPOSAL_ID AMOUNT --dest_label=DONOR_LABEL [ --dest_address=DONOR_ADDRESS --change_address CHANGEADDRESS / --change_label CHANGE_LABEL --sign --send --wait --check_round=ROUND ]`

Mandatory:

* PROPOSAL_ID: Transaction ID of the proposal to signal for.
* AMOUNT: Amount in coins to signal availability.

The donor address can be entered in two different ways:

* DONOR_LABEL: The label (name) you assigned to your Donor Address. This must be an address the donor controls. This is an easier variant of the dest_address command.
* DONOR_ADDRESS: The Donation Address where the coins should be transferred. The address cannot be used for other donations to the same proposal.

Mandatory to actually send the signalling transaction (see above):

* --sign: sign signalling transaction
* --send: broadcast signalling transaction 

Optional:

* CHANGE_ADDRESS: Change address (address for change coins, default: address used to send).
* CHANGE_LABEL: Label of the change address (easier way)
* --wait will conduct the transaction in the next suitable signalling period. You must leave the computer on for that.

**Basic command:**

`pacli donation signal PROPOSAL_ID AMOUNT DONOR_LABEL --sign --send --wait`

This will send the signalling transaction in the next suitable round. Consider a dry run (without --sign, --send and --wait) before so you can spot potential errors.

## Locking donation

`pacli donation lock PROPOSAL_ID [ --amount=AMOUNT --reserve=RESERVE_AMOUNT --reserve_address=RESERVE_ADDRESS / --reserve_label=RESERVE_LABEL --change_address=CHANGE_ADDRESS / --change_label=CHANGE_LABEL --manual_timelock=TIMELOCK --sign --send --wait --check_round=ROUND --new_inputs]`

Mandatory:

* PROPOSAL_ID: Transaction ID of the proposal to donate to.

Mandatory to actually lock the funds (see above):

* --sign: sign locking transaction
* --send: broadcast locking transaction 

Optional:

* RESERVE_ADDRESS: The reserve address is used to reserve a slot in the next round (see [description here](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens-Alpha-Tests#donation-step-2b-reserve-funds-for-later-rounds)). It must be different to the Donor Address you specified in the Signalling Transaction and other donor addresses you used for this proposal.
* RESERVE_LABEL: Instead of entering the address you can use the label of the address with the --reserve_label option.
* RESERVE_AMOUNT: The amount to reserve.
* AMOUNT: Amount of coins to lock. If not given, automatically the slot value is used - in this case make sure you have enough balance on this address to fill it (if the balance is less than the slot, the whole balance minus fees is used).
* TIMELOCK: Normally the timelock is calculated automatically but you also can specify a value manually. Take into account that for the donation to be valid it must be locked until the last block of the *working period* of the Proposer.
* CHANGE_ADDRESS: Change address (default: address used to send) for remaining coins not used in the transaction.
* CHANGE_LABEL: Simple mode, uses the label instead of the address.
* --new_inputs allows to use other funds on the address than the inputs of the Signalling/Reserve transaction.
* --wait will conduct the transaction in the next suitable locking period. You must leave the computer on for that.

**Basic command:**

`pacli donation lock PROPOSAL_ID --sign --send --wait --new_inputs`

This will send the locking transaction in the next suitable round. Consider a dry run (without --sign, --send and --wait) before so you can spot potential errors. If you add `--new_inputs` at the end you make sure that the transaction is conducted even if you moved funds from the donor address, as long as you have enough balance at this address.

## Donation and Donation Release

`pacli donation release PROPOSAL_ID [ --amount=AMOUNT --reserve=RESERVE_AMOUNT --reserve_address=RESERVE_ADDRESS / --reserve_label=RESERVE_LABEL --change_address=CHANGEADDRESS --sign --send --wait --check_round=ROUND --new_inputs]`

Mandatory:

* PROPOSAL_ID: Transaction ID of the proposal to donate to.

Mandatory to actually send the donation (cannot be taken back!):

* --sign: sign donation transaction
* --send: broadcast donation transaction 

Optional:

* CHANGE_ADDRESS: Change address (default: address used to send).
* RESERVE_ADDRESS: The reserve address is used to reserve a slot in the next round (see [description here](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens-Alpha-Tests#donation-step-2b-reserve-funds-for-later-rounds)). It must be different to the Donor Address you specified in the Signalling Transaction and other donor addresses you used for this proposal.
* RESERVE_LABEL: Instead of entering the address you can use the label of the address with the --reserve_label option.
* RESERVE_AMOUNT: The amount to reserve.
* AMOUNT: Amount of coins to donate. If not given, automatically the slot value is used - in this case make sure you have enough balance on this address to fill it (if the balance is less than the slot, the whole balance minus fees is used).
* CHANGE_ADDRESS: Change address (default: address used to send) for remaining coins not used in the transaction.
* CHANGE_LABEL: Simple mode, uses the label instead of the address.
* --new_inputs allows to use other funds on the address than the inputs of the Signalling/Reserve transaction. **Note**: In the donation release transaction this means that you don't use the funds you locked in the LockingTransaction.
* --wait will conduct the transaction in the next suitable donation period. You must leave the computer on for that.

**Basic command:**

`pacli donation release PROPOSAL_ID --sign --send --wait`

This will send the donation release transaction in the next suitable round. Consider a dry run (without --sign, --send and --wait) before so you can spot potential errors.

## Issuing the tokens

Donors and Proposers can claim PoD tokens after the end of the Final Distribution Period. They must set their **donor** or **proposer address** as their main address before. The default behaviour is that the tokens are sent to this address.

For **donors**, the command is:

`pacli card claim_pod_tokens PROPOSAL_ID [ --receiver RECEIVER --payment PAYMENTS --verify --sign --send ]`

For **proposers**, who want to claim tokens for the missing donations, the command is:

`pacli card claim_pod_tokens PROPOSAL_ID --proposer [ --receiver RECEIVER --payment PAYMENTS --verify --sign --send ]`

Mandatory:

* PROPOSAL_ID: ID (transaction id) of the proposal you donated for (or are the issuer).

Mandatory to actually create the tokens ("issue the cards"):

* --sign: sign card issue transaction
* --send: broadcast card issue transaction 

Optional:

* PAYMENTS: If you want to make a payment (or various) with the tokens you claim, you can specify here the amount of each of them. The sum of the amounts cannot be higher than the reward corresponding to your slot. If there are tokens left, they are issued to your donor/proposer address.
* RECEIVER: List of the receivers of the payments specified in PAYMENTS. The length of the list of receivers must be equal to the length of the list of payment amounts.
* DONATION_TXID: Transaction ID of the donation.

**Basic command for donors:**

`pacli card claim_pod_tokens PROPOSAL_ID --sign --send`

This will send the cards to your donor address. If the distribution hasn't finished yet, then the command will terminate with an error. After one confirmation, you can see them on your address with the **card balances** command (see below).

# Other useful commands

## Cards (tokens)

`pacli card balances DECK_ID`

Retrieves the balances of all addresses for a token. It works with regular PeerAssets tokens (e.g. Voting Tokens) and with PoD tokens. Take into account that if you claimed or received tokens and the transaction was not confirmed, the tokens will not be shown here.

## Proposals

`pacli proposal info PROPOSAL_ID`

Gives some information about the proposal transaction. Still rudimentary and technical, mainly for debugging.

`pacli proposal state PROPOSAL_ID`

Gives information about the state of a proposal, for example the blocks where the slot allocation rounds begin, and the number and values of donations. Also still rudimentary and technical.

`pacli proposal my_donation_states PROPOSAL_ID`

Shows all donation states (which contain all transaction related to a donation: signalling, locking and release transaction) of the current active address.

`pacli proposal all_donation_states PROPOSAL_ID`

Shows all donation states for a proposal, regardless of the address.

`pacli proposal list DECKID`

Shows all proposals and the periods where there are in (see codes below).

`pacli proposal get_votes PROPOSAL_ID`

Shows the number of votes in both rounds (if available).

`pacli proposal current_period PROPOSAL_ID`

Shows the current period of a proposal.

`pacli proposal all_periods PROPOSAL_ID`

Shows all periods and phases of a proposal.

`pacli proposal my_votes [ --advanced ]`

Shows all votes to proposals made from a certain address. Advanced mode (slow!) also shows the voting weight of each one. 

## Address

`pacli address show_all`

Shows all addresses with keys saved in the keyring and their balance. (Does not show private nor public keys.)

NOTE: This command needs gnome-keyring as a dependency.

## Donation

`pacli donation show_slot PROPOSAL_ID [ --satoshi ]`

Shows the slot of your donation, i.e. the optimal amount to donate to maximize the token reward. The amount is shown regularly in coins, unless you use the --satoshi flag, then it's shown in satoshi (minimal units).

NOTE: For show_slot to work, the donor address (i.e. the address to where you sent coins in a Signalling transaction) must be your main address. You can use set_main to change the main address at any time (see section "Address").

`pacli donation check_tx TXID`

Gives information about a donation, locking, signalling or voting transaction or a proposal creation.

# Codes for periods of the Proposal Lifecycle

The Proposal Lifecycle is the period between the submission of a Proposal and the completion, i.e. when the requested funds were donated.

For each period there is a code, consisting in a letter, from A to E, and a number. The letters refer to Distribution Periods (epochs). For example, B is the distribution period where the Initial Vote and the initial slot allocation rounds take place, and D is the distribution period with the Final Vote and the Final Slot Allocation.

The letters have the following significance:
A - Periods before the first cycle.
B - First Voting/Donation Epoch: Distribution Period with the Initial Vote and Initial Slot Allocation.
C - Working periods (this phase lasts normally several distribution periods).
D - Second Voting/Donation Epoch: Distribution Period Period with the Final Vote, Donation Release and Final Slot Allocation.
E - After the second cycle.

## Before the First Voting/Donation Epoch

* Period A0: Before the proposal submission (blockchain is probably not completely synced).
* Period A1: Before the distribution start of the Initial Phase.

## First Voting/Donation Epoch
* Period B0: Before the distribution start of the Initial Phase (security period).
* Period B1: Voting Round 1.
* Period B10, 20, 30, 40: Initial Slot Distribution, Signalling Phase round 1-4.
* Period B11, 21, 31, 41: Initial Slot Distribution, Locking Phase round 1-4.
## Distribution periods where the Project is working
* Period C0: Working phase (no voting nor slot distribution ongoing).
## Second Voting/Donation Epoch
* Period D0: Before the distribution start of the Final Phase (security period).
* Period D1: Voting Round 2.
* Period D2: Donation Release Period.
* Period D10, 20, 30, 40: Final Slot Distribution, Signalling Phase round 1-4.
* Period D11, 21, 31, 41: Final Slot Distribution, Donation Phase.
* Period D50: Remaining period of Final Phase.
## Distribution periods after the token issuance
* Period E0. All distribution phases concluded.