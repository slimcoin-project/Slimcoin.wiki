**Announcement 04-14-21: For the donation test, you must use the newest version. Please go to the section [Update pypeerassets or pacli](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens-Alpha-Tests#update-pypeerassets-or-pacli) and update first pypeerassets, then pacli.**

Here you can find instructions for the **Proof of Donation tests of Q1/Q2 2021**. The current test starts at **April 15, 2021** and will probably last at least until the end of the month. The focus of the tests in April is on the **donation process**, while the voting system (which was tested in February) can continue to be tested.

NOTE: The commands are for a system with an Unix-style shell (e.g. bash).

It is recommended for all participants to read the [description of this token](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens) before participating. It is a token with pretty complex rules but they all have a purpose (mainly regarding incentives/game theory).

If you get an error while testing: Some are already identified, see the section **Known bugs** below.

# How to participate

## Needed software

1) If you don't have, make sure you have **Python 3.6+** and **pip** (version 3, also called pip3 in some operating systems and distributions) installed, and also **git** for the installation method provided here. I have tested the last version with Python 3.9. Python versions earlier than 3.6 could possibly not work because they treat dictionaries - a data structure used extensively in the code - differently.

2) Download Peercoin 0.9, start it and sync Peercoin 0.9's testnet (should be ready in few hours)

3) Select a path where you want to install the pypeerassets/pacli software and change to it.

       cd /path/to/installation

4) Download the **at** branch of pypeerassets here and install it with pip3:

       git clone https://github.com/d5000/pypeerassets.git
       cd pypeerassets
       git checkout at
       pip3 install .

5) Download the **at** branch of pacli here:

       git clone https://github.com/d5000/pacli.git
       cd pacli
       git checkout at

6) Pacli unfortunately needs an additional step **before** you can install it with pip3. Go to the path you installed it, change to the **pacli** folder. Search for the file **default_conf.py** and open it with a text editor. Search for the following two lines:

        "rpcuser" : "USER",
        "rpcpassword" : "PASSWORD",

	 To enter the correct values, open your Peercoin configuration file (**peercoin.conf**). Replace "USER" with the "rpcuser" value in the peercoin.conf file, and "PASSWORD" with the "rpcpassword" value. You should also confirm that the "rpcport" value is correct (default: 9904).

	 If you don't have a peercoin.conf file (this can happen if you never used Peercoin as a daemon, but peercoind will always complain about it!), create one in the Peercoin configuration directory (~/.peercoin on Unix systems, %APPDATA%\Peercoin on Windows) and enter an arbitrary rpcuser and rpcpassword value there (can be almost anything, only I think some special characters will not work so better use letters and numbers).

7) Now you can install pacli with pip3:

       cd /path/to/pacli
       pip3 install .

	 Note: The "period" symbol (.) is mandatory. Also, you **must** install pypeerassets before pacli. Otherwise pacli will install "vanilla" pypeerassets from a public repository, which doesn't support the token type we're testing, and will lead to all sorts of errors.

8) You can use pacli now in the following way, while Peercoin Testnet is running:

       pacli command_category command

	 The command categories are **config, deck, address, transaction, card, and proposal**. See below for some examples. You can use **--help** after each category to get some basic help.

### Update pypeerassets or pacli

If there is a new version of pypeerassets or pacli available (will be announced on Discord and on the top of this page) you should use it as it very likely fixes important bugs. Proceed in the following way to update:

1. Go to the folder where you installed pacli or pypeerassets and enter the following command to update to the newest version (if an error gets thrown you're most likely not in the correct folder):

       git pull --ff-only

2. Now you must install the new version again with pip/pip3.

       pip3 install --upgrade .

**IMPORTANT**: Always when you upgrade both packages, you should upgrade first pypeerassets and then pacli.

### Import voting address into Pacli

**This is only necessary if you want to vote. If you only want to participate in the (April) donation test, skip this part.**

Once everything is installed, the first thing you have to do is to import the testnet address where I sent you the Voting Tokens into pacli.

First export it from Peercoin:

    peercoin-cli dumpprivkey ADDRESS

Then import it into pacli with the following command (this will assign the label (name) "voting" to the address):

    pacli address new_privkey --key=PRIVATEKEY --wif --label=voting

Set "voting" as your main key:

    pacli address set_main voting --backup=old_mainkey

You can always see your current Pacli address with the following code:

    pacli address show

To see the balance in testnet PPC, type:

    pacli address balance

### Initialize deck

Before you use the PoD tokens functions, you will need to initialize the PoD Deck:

    pacli deck dt_init 4151f408a453af433ba1239ed8be8c9a549234980c7c053f3255ea7988b07d00

This imports relevant addresses into your Peercoin wallet: all [P2TH](https://github.com/peercoin/P2TH) addresses from the Proof of Donation Token deck and one from the Voting Token deck. **This step is important**, otherwise it's likely you get a lot of strange errors.

Rescanning the blockchain manually is not more needed, it was included in the command.

### Other basic commands

To see some info of the voting token, type:

    pacli deck info 0060df40abb2c95848030ec33b6aba255bf7eb1fb95d2be1c9513f2abe7028d0

To see the balances of the voting token (including your own's), type:

    pacli card balances 0060df40abb2c95848030ec33b6aba255bf7eb1fb95d2be1c9513f2abe7028d0

If you want to return to the old mainkey for whatever reason (e.g. if you have transferred voting tokens to it):

    pacli address set_main LABEL

LABEL being the label of the address you want to change to. With the same command you can later return to the "voting" address, or to any other label you have created with the new_privkey command.

## Other things you need

You will need Peercoin testnet coins (about 100 are enough but 1000 is better if you want to participate extensively in the tests). You can mine them or send me a message to mine so I send some to you.

If you want to try voting, you will need Voting (SDP) tokens. These tokens are necessary at the start of the test, because in the first rounds no tokens will have been distributed. This is a regular PeerAssets token I will create and send to all participants.

## Test roadmap

Note: The test does normally not need you to be online at a specific time of the day, but certain actions like voting, signalling, locking and donation phases have to be done in specific periods which span several dozens to hundreds of blocks. I will configure the periods so that most periods are around 2 days long, so you have plenty of time and nobody is restricted by the timezone they live in.

There is also a function which allows you to "plan" a transaction in advance for a specific period, so you can let your computer running and it will conduct the transaction when the block height is reached. For example, if the "voting period" is from block 490000 to 491000 and you enter the command at block 489990, it will wait 10 blocks for block 490000 until it creates and broadcasts the transaction.

The test actions themselves should not take more than 5 minutes for you.

This is the rough "roadmap":

1) At the beginning of the test, I will create a **deck**. This is the "token" system. Deck creation is achieved with a regular transaction, and the deck's **ID** (called DECK_ID here) is the transaction id.

2) I will also create a **proposal**. This is the announcement that someone is requesting donations. The Proposals are also regular transactions, and its ID is also its transaction ID.

3) Each proposal lifecycle has **different phases** (for a more detailed description see the concept description of the PoD token):

a) Voting Phase 1: In this phase the Voters can vote positively or negatively for a Proposal (see: "Who is a Voter?" below).

b) Slot distribution phase 1: In this phase, potential donors can "signal" that they have funds available for a donation to the Proposal. If there are more donors than requested coins, then each donor gets a "slot" - an amount to donate which will result in the maximum token earning.

c) Working phase. This is the phase where the Proposer normally works on their project. In the test, nothing happens here :)

d) Voting Phase 2: Once the deadline for the working phase has passed, the Voters will vote again, approving the work or not. Only Proposals approved in both voting rounds will get donations.

e) Donation release phase. The donors of round 1 now have to release their donations to get elegible for tokens.

f) Slot distribution phase 2: Like in phase 1, if there are still tokens left to be distributed, other donors can jump in.

g) Token Issuance. The donors can now issue (get) their tokens as rewards from their donation. If there are still tokens left, the Proposer can claim the rest of the tokens.


You can always check the current period of the test with the following command (see the PROPOSAL value in the section about the specific test):

    pacli proposal current_period PROPOSAL

If you want to check other blockheights:

    pacli proposal current_period PROPOSAL --blockheight=BLOCKHEIGHT

To get the current blockheight simply use peercoin-cli:

    peercoin-cli getblockcount

You can also list all proposals which were submitted for a specific deck, and see the periods they're in:

    pacli proposal list DECK_ID

## Test 1: Voting test (End of January 2021 - Second February week)

This test will run from **around January 30/31** to the **first week of February 2021**. Only the voting functions will be tested in this round. They don't depend on any "donation" transactions. This period will start when all participants received their Testnet coins and Voting tokens.

This is the proposed roadmap (To be confirmed, **once the deck is launched I will add the exact block heights for each phase**):

**Before round 1**: January 31 to February 1, until **Block 486185**. You can play around with the voting token, transfering it to other addresses.

The voting token balance of an address is the (confirmed) amount on that address **at the first block of the Distribution Period which contains the Voting Period**. This **deadline** is **Block 486150**, at the morning of February 1. See the section "Play around with Voting token". There is a short "pause" between this block and the start of the voting period.

**Voting round 1**: February 1 - 3/4, from **Block 486186** to **Block 486473**. In this period, which lasts around 48 hours, (288 blocks, at a rate of 144 per day) each Voter can issue voting transactions (see below). The first one counts.

**Slot distribution/Working period**: February 3/4 - February 13. The slot distribution period (which for this test is meaningless) lasts from **Block 486473** to **Block 487075**, and then the "working period" for the Proposer project lasts from **Block 487076** to **488001** . In this period votes are invalid, so it's not so important to stay online. But you can always check the voting state (how many votes were issued), and you can issue "fake" votes to check that they really are **not** computed. You can also transfer voting tokens around for Round 2. This period will be used for bugfixes and improvements, and probably a new version of pacli/pypeerassets will be published before round 2.

**Voting round 2**: February 13/14 - February 15/16.
- Deadline for token balance is **block 488001** (approximately, at ~20-24 h UTC at 13/2). Until this moment you can still move around voting tokens, later these transfers won't have effect.
- Voting period begins at **block 488038** and lasts until **block 488326**. Again, in this period each Voter can issue voting transactions.

### Deck and Proposal IDs

**NOTE**: These were the tokens in the test in February. For the April/May tests see below.
Proof of Donation Test Deck and other IDs:

**PoD Test Deck ID:** 4151f408a453af433ba1239ed8be8c9a549234980c7c053f3255ea7988b07d00

This is the Proof of Donation token.

**Proposal ID:** de93886ccc841e13f7559dc54851b3c46b41f7c5ebd806840439326a13fae421

The first "Proposal" which can be voted. Maybe later there will be added more.

**Voting Token Deck ID:** 0060df40abb2c95848030ec33b6aba255bf7eb1fb95d2be1c9513f2abe7028d0

The Voting token enables to vote for the Proof of Donation token in the first 20 so-called "Distribution Periods".

### Preparation 1: Request SDP tokens

To vote, you need to request some **voting tokens**. This is necessary because at the start there will be no PoD tokens distributed, so an additional token is needed. Request tokens at Discord per PM to @d5k or at Bitcointalk to @d5000.

### Preparation 2: Start Peercoin client

First: Your peercoin client must run all the time in headless/daemon mode, so if you haven't done already so, start it:

    peercoind -testnet

If you still didn't, import your voting address and initialize the deck (see above) before continuing.

### Voting

Before you vote make sure you have at least a balance of 0.02 testnet PPC (in a single output) for fees.

You can vote positively or negatively for the Proposal with the following code (note: these are the current commands, which have changed in April 2021):

    pacli proposal vote PROPOSAL_ID "yes" --sign --send

    pacli proposal vote PROPOSAL_ID "no" --sign --send

The "--sign --send" part at the end will definitively broadcast the transaction. You can omit them to do tests with the command.

Update 02-12: The command will now wait for a confirmation. If you want to omit this, add `--confirm=False` at the end of the command.

If you want to vote in the voting phase 1 but don't know if you have time you can do the following:

    pacli proposal vote PROPOSAL_ID YOUR_VOTE --check_phase=0 --wait --sign --send

For phase 2:

    pacli proposal vote PROPOSAL_ID YOUR_VOTE --check_phase=1 --wait --sign --send

A simplified option was added in April 2021, which simply votes when the *next* voting phase begins:

    pacli proposal vote PROPOSAL_ID YOUR_VOTE --wait --sign --send

This will wait until the block height for the specified phase has been reached, and then broadcast the transaction (computer and peercoin client must be obviously running).

Note: Your last vote (per voting address) always counts. This means you can always change the vote until the end of the round is reached.

### See voting state

This is perhaps the most important part of the test, because it will show us if the algorithm computes the votes correctly.

    pacli proposal get_votes PROPOSAL_ID PHASE

PHASE can be 0 or 1, 0 being the initial phase or first round, 1 the final phase or second round.

This shows how many positive and negative votes the Proposal got. The votes are already weighted by the balance of the Voting Token each voter had at the start of the voting round. So if you had 3 tokens at this moment, you will have 3 times more voting weight than an user with 1 token.

(This function can be a bit slow. There are lots of calculations involved. Probably it can be optimized a bit more, but this has currently low priority.)

### Play around with the voting token

If you own Voting Tokens, you can transfer them to another address with the following command (if you do it before the voting period has started, this will change the balance of all addresses accordingly):

    pacli card transfer --deckid=0060df40abb2c95848030ec33b6aba255bf7eb1fb95d2be1c9513f2abe7028d0 --receiver=[RECEIVERADDRESS] --amount=[AMOUNT] --sign --send

The voting token has 2 decimal places, so the smallest unit you can move is 0.01. The brackets are mandatory.

To import the receiver addresses for this test into Pacli, which is necessary enable you to vote with these addresses, simply use the **new_privkey** command like [described above](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens-Alpha-Tests#import-voting-address-into-pacli), using another name for the **label** option. To change to this address use the **set_main** command.

You can also specify various receivers and amounts, separating them with commas (note that all spaces have to be escaped with "\"!)

### List proposals

Try out this command to see the proposals of a deck (with an id DECKID) and the period they're currently in:

    pacli proposal list DECKID

### List DT decks

    pacli deck dt_list

### Known bugs

#### KeyError: "blockhash" (solved/workaround)

There is currently one major bug known, which is a problem of the core PeerAssets software and can be annoying: If **you or any other user submit any transaction with pacli** (card issue, transfer, voting, donations) and the transaction is accepted, then when trying out several other pacli commands until the transaction is confirmed, you will an error with the following last line:

    KeyError: 'blockhash'

As written this can also happen if any other user did a Pacli/pypeerassets transaction, so it **can appear totally unexpectedly**. Your only option is to wait until the transaction has confirmed.

I will try to create a workaround for this bug in the next version, but I'm also preparing a bug report for [https://github.com/peerassets/PeerAssets](PeerAssets).

**Update 02-02**: A workaround has been applied. Thus this bug is unlikely to appear anymore.

#### Disappearing voting tokens (not really a bug, unlikely with new weight mechanism)

If one holder of a SDP voting token sends the absolute minimum of tokens (e.g. if the token has 2 decimals, 0.01 tokens, and if it has 4, 0.0001) to another voter, this amount can mysteriously "disappear" if the weight of the SDP token is reduced in the current round. The amount will be deducted from the sender and granted to the receiver if one uses the `card balances` command, but it will not increase the receiver's "voting weight".

The reason is the rounding algorithm. All numbers are rounded down to the next decimal. So for example, a value of 1.309 becomes 1.30 if the token has 2 decimal places. This, combined with the decreasing weight of each SDP token (see [here for details](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens#special-distribution-periods-sdp)) causes the "disappearance": The value of 0.01, when a weight of 95% is applied, becomes 0.0095, but this value is rounded down to 0.

Note: With the new weight mechanism introduced in the pypeerassets version from February 13, 2021, this flaw is actually very unlikely to appear. It is however still possible: if you transfer the minimal unit in a distribution period, and after this transaction a proposal is approved completely, then in the next distribution period (after the proposal's approval) the unit will "disappear" like described here.

## Test 2: Test of the donation process (signalling/locking/donation chain, April 2021)

### Preparation

* You will need to generate at least one specific address which will be your **Donor address**. For each donation to the same proposal you must create another donor address. It is easiest with the new **fresh** command described below, because you don't need to import it into your Peercoin client nor into pacli.
* You can create an additional address as the **origin address**, from where you signal the coins you want to donate. This may be better to avoid confusion.

Quick commands to copy, to create both a fresh donor address and origin address (the "show" flags shows the address):

        pacli address fresh origin_address --show
        pacli address fresh donor_address --show

These addresses are already saved in your wallet and do not need to be imported. You can transfer funds to them like to any others with your Peercoin client.

Before donation, transfer funds now to the origin address. You can always change to it with the **set_main** command:

        pacli address set_main origin_address --force

which will show the address.

### The Proposal Lifecycle, step by step

Each 926 blocks (~6-7 days) there is a new Distribution Period. In this period, 10 tokens are generated for donors. However, they are only distributed if there are Proposals which were voted positive. Proposals are projects which aim to be supported by donations.

For a new Proposal to be approved it will have to go through several steps with distinct phases.

1. **Initial Phase**: This phase begins when the proposal is submitted.
  * Voting Phase. Proposals are voted by the holders of voting tokens. Only Proposals with more positive than negative votes are eligible to continue the process.
  * **Slot distribution phase, signalling phase**: People who want to donate to the project which submitted the Proposal will have to announce the amount publicly with an on-chain transaction. This transaction is called a Signalling Transaction.
  * **Slot distribution phase, locking phase**: People who have signalled funds and aim to get tokens for a donation must lock their funds until the distribution the Proposal creator has specified as the end of the working phase. The slot distribution has 4 rounds with distinct rules described [in this part of the description of the PoD Token rules](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens#donation-process).
2. **Working Phase**: the time the Proposer has defined for their work.
3. **Final Phase**: Begins when the working phase has ended. The Proposer is now expected to show the results of their work.
  * **Final Voting Phase**: The token holders can vote again. Now they decide if the Proposal has met their expectations. If the project is voted positively the last step - the proper Donation period - begins.
  * **Donation Release Phase**: The donors who locked funds in the Initial Phase now have to release their donations. If this is done correctly, they acquire the right to get tokens.
  * **Final Donation Phase**: This round happens when the donors donated less coins than the Proposer required. Like in the Initial Phase there are 4 rounds with distinct rules. See again [the token rules](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens#donation-process).
4. **PoD Token Issuance**. After the Final Donation Phase has ended, donors have to wait until the end of the distribution period to be able to issue tokens (see below).
5. **PoD Proposer Issuance**. If after the 4 final donation rounds the donations still are less than the required by the Proposer, the Proposer himself can claim the quantity of tokens which would correspond to him if he had donated the missing coins.

### Donation step 1: Signal the amount of the planned donation

The **signalling** process is described [here](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#signalling). Basically, "signalling" consists in transferring the number of coins you are willing to donate from one address to another one (you must have control over both) using a special format which "marks" the coins as signalled. You have to indicate the Proposal for which you signal these coins.

The address where you transfer the coins to in the Signalling Transaction is called your **donor address**. You can use it only once for each Proposal you support, because it serves to identify your donation among others. For example, if you participate in round 0 and 1, then for each of them you must use a new donor address. You can, however, re-use addresses you used for other purposes, even for donations to other Proposals.

After each one of the first three rounds (0, 1 and 2), the algorithm sums all signalled amounts. If this value is higher than the amount requested in the Proposal, then the algorithm calculates a **slot** for each potential donor. A slot is a number of coins which corresponds to the proportion of the own donation in comparison to the total signalled amount of all potential donors in this round.

As this may be the most complex concept of the PoD token, a short example:

* The Proposer has requested 10 coins
* You have signalled 6 coins to donate
* Another donor has also signalled 6 coins
* The total amount is 12, but it is superior to the requested amount by the Proposer.
* The proportion of your donation in comparison to the total signalled amount is 0.5 (50 %).
* Your slot will be 5 coins (50 % of the 10 requested coins).

In other words, the slot can be described as the **optimal amount to donate** because it maximizes your token reward in comparison to the donated amount.

If the total signalled amount is equal or lower than the amount requested by the Proposer, the slot is equal to the amount you signalled (this means: you cannot increase it donating more!).

If in a round the requested amount of the Proposer is reached, then the phase ends. If not, then there are up to three rounds more where the rest is assigned. The fourth round (3) is a **first-come-first-serve round**: the donors who signal first (according to block and position in a block) get the full slot.

There is also a priority mechanism. Each person wanting to donate can issue Signalling Transactions freely in rounds 0 and 3 (the first and the fourth round) of the Initial Phase. In round 1 and 2, signalling is restricted to those who have donated the amount corresponding to their slot in the previous round. The goal of this rule is to incentive an early participation and commitment and discourage speculative waiting until the last moment.

### Donation step 2: Lock the amount until the work has been done (round 0-3)

A **Locking Transaction** is an on-chain transaction which blocks spending of the coins until the end of the working phase (see above) of the Proposer. Signalling is almost free (everybody could simply move all his coins just to speculate, they would only lose transaction fees), so a second step is needed to ensure the commitment of the potential donor to really reserve the coins for a donation to the Proposer's project. The potential donor does however not give up control of his coins: they can decide to abort the donation in the second round.

Before you issue the Locking Transaction, you must set the Donor address your main address. The command to [lock the coins](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#locking-donation) is simple, it has plenty of options but they are only needed in very special cases. In the simplest form (with the --wait flag), the algorithm calculates the value of your slot (see above), waits until the next "locking period" begins, and then creates and broadcasts the Locking Transaction to the network.

All donors who have signalled coins in the first four rounds (round 0 to round 3) must lock them to be taken into account in the token distribution. In the last four rounds, in contrast, this step is omitted, you donate the coins directly.

### Donation step 2b: Reserve funds for later rounds

When you lock funds, you can signal funds for the next round in the same transaction, transferring coins to a **reserve address**. This is called **reserving funds**. Take into account that in the second and third round (round 1 and 2) only those potential donors who "fill their slot" (i.e. lock an amount equal or higher then the calculated slot, see above) will be taken into account.

When funds are reserved, they are at first **not** locked. Only in the next round, when you are sure that you have chances to get a slot because there are still donations missing, you can lock the funds to participate in it.

The reserve address is also considered a **donor address**. This means you must use another address each time you reserve funds for a donation to a particular Proposal. You also can't use a donor address you used for a Signalling Transaction.

See the syntax for this step in the [Locking Transaction](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#locking-donation) section of the manual.

### Donation step 3: Release the donation to the proposer (all rounds)

Once the Proposer has finished their work, and the token holders have positively voted for it, the **donation release** phase begins. Here, the donors should transfer the coins they want to donate to the Proposer's address.

As normally most people will want to donate the exact quantity corresponding to their slot (to maximize their reward in PoD tokens) this is the standard behaviour. So you only have to specify the Proposal ID (the transaction ID of the Proposer) in the command, the address of the Proposer is automatically retrieved from his Proposal transaction, and the amount is your slot.

You can of course donate less or more than the slot (donating less will also lessen your reward in tokens, but donation more wouldn't increase it!) and specify this in the donation release transaction.

See the proceedment [in this section of the manual](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#donation-and-donation-release).

### Donation step 4: Signalling and direct donations in the final rounds

When more donation rounds are necessary because the Proposer's requirements have not been satisfied by the donors (after all, donors can chose to not donate, or donate less than they locked), then up to **four additional donation rounds** occur with a similar scheme than the initial 4 rounds - they all involve a signalling and a donation phase.

There are however several differences: First, there is no locking of the funds, they must be donated directly. And second: In the first two rounds, only those donors who have participated in the initial 4 rounds and donated an amount corresponding to their whole slot in the release phase can participate. This creates an incentive to participate in the first phase. In the last two rounds participation is free for all willing potential donors. Round 7, the last round, is again a first-come-first-serve round, aiming to fill the missing coins in the easiest way possible.

The signalling process is similar to the Initial Phase, see [here for the documentation](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#signalling). In round 1 you can reserve funds for round 2 like it was possible in the Locking phase. The donation command instead is similar to the donation release, see [this section of the manual](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#donation-and-donation-release).

### Getting the token reward

Once the distribution period which contained the voting, release and final donation rounds has concluded, you need to perform a PeerAssets transaction to get the tokens corresponding to your donation. See [here](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#issuing-the-tokens) for the documentation of the command.

You can do this transaction at any time. It is however necessary to get the right to vote, so it is recommended to submit it as early as possible. You can even make payments to other people with the transaction.

NOTE: Currently this process is manual: you must know the quantity of tokens you can issue, otherwise the process will fail. This will be automatized in the next alpha release, hopefully before the command will be used.

### Proposer issuance

When not the whole requested amount is donated, Proposers can get tokens with the same command than Donors. (Also here, the process is currently manual, an automatized variant is planned).

### Send a new proposal

You can send a proposal at any time with the procedure described [here in the Alpha manual](https://github.com/slimcoin-project/Slimcoin/wiki/Trustless-Donation-Tracker-Tokens---Alpha-Manual#create-proposal).

If there is enough time to vote and assign slots in the current distribution period (926 blocks in the current token), then the voting starts a few blocks after the Proposal submission. The length of the voting period is defined by the Proposer.

### Blocks and phases (April/May)

This is for the first deck/proposal combination, launched on April 13. There will be probably more later. 

* **Deck:** 4151f408a453af433ba1239ed8be8c9a549234980c7c053f3255ea7988b07d00 (same as in the voting test)
* **Voting deck:** 0060df40abb2c95848030ec33b6aba255bf7eb1fb95d2be1c9513f2abe7028d0 (same as in the voting test)
* **Proposal:** 41e38b09b07147a794d79916c8128612378bfaece0231ad5efa13a08a2fb588f
* **Requested amount in the proposal:** 50 tPPC (a low value was chosen to test the slot mechanism properly)

* **Start of Initial Phase:** block 497262
* **Initial Phase Voting period:** 497298 - 497585
* **Initial Phase, signalling round 0:** 497586 - 497621
* **Initial Phase, locking round 0:** 497622 - 497657
* **Initial Phase, signalling round 1:** 497658 - 497693
* **Initial Phase, locking round 1:** 497694 - 497729
* **Initial Phase, signalling round 2:** 497730 - 497765
* **Initial Phase, locking round 2:** 497766 - 497801
* **Initial Phase, signalling round 3:** 497802 - 497837
* **Initial Phase, locking round 3:** 497838 - 497873
* **Working Phase:** 498188 - 499114
* **Final Phase Voting period:** 499150 - 499437
* **Donation Release Phase:** 499438 - 499725
* **Final Phase, signalling round 4:** 497586 - 497873 (this phase includes reserve transactions of the whole initial distribution period)
* **Final Phase, locking round 4:** 499438 - 499725
* **Final Phase, signalling round 5:** 499798 - 499833
* **Final Phase, locking round 5:** 499834 - 499869
* **Final Phase, signalling round 6:** 499870 - 499905
* **Final Phase, locking round 6:** 499906 - 499941
* **Final Phase, signalling round 7:** 499942 - 499977
* **Final Phase, locking round 7:** 499978 - 500013
* **Issuance:** after block 500040