This lists protocol breaking changes of Peercoin since version 0.5, which is the last one compatible with Slimcoin. It is part of the [Slimcoin Upgrade Path](https://github.com/slimcoin-project/Slimcoin/wiki/Slimcoin-upgrade-path).

Most of these changes are assigned to a protocol version, so it's probably enough to simply push the protocol activation switch time (e.g. ProtocolV07SwitchTime) into the future. This is however not always the case, a few smaller changes which may break the compatibility are not assigned to such a version and must thus be probably manually reverted.

It is not guaranteed that the list is complete, there may still be incompatibilities. See also the [list of probably not-breaking but important changes](https://github.com/slimcoin-project/Slimcoin/wiki/Slimcoin-upgrade-path%3A-Protocol-breaking-changes-in-PPC/#policy-rules-and-other-non-breaking-but-important-changes). However these seem to be the most important changes.

(List may still see updates! May 19/23)

NOTE: as there are lots of commits, some links to points in PPC's commit history are included, in particular before the big rebasings (to BTC 0.8, 0.16, 0.20 and 0.23).

# Important additional change

MIN_PEER_PROTO_VERSION in version.h has to be reverted to the value 209. This is the value the comparable variable MIN_PROTO_VERSION has in the old Slimcoin code. This variable sets a minimum version for peers to connect to.

# Breaking and partly breaking changes in Versions

## Version 0.6 (rebase to BTC 0.8) (Oct 25, 2017)

(Rebase approx. until: https://github.com/peercoin/peercoin/commits/master?after=b3ccae5bc8ff244c94eb5dd7a66debef241fca62+12669&branch=master&path%5B%5D=src&qualified_name=refs%2Fheads%2Fmaster)

### 90% supermajority softfork including

 * BIP34: block height in coinbase => this is probably the current BTC softfork mechanism. Probably NOT included in SLM currently. Original Bitcoin pull request: https://github.com/bitcoin/bitcoin/pull/1526
 * OP_CHECKLOCKTIMEVERIFY => already included in SLM

Commit ProtocolV06:

 * https://github.com/peercoin/peercoin/commit/91c8c8df0ff36d29ef28d82cd02789b52f6bcf26

Related later commits:
 * https://github.com/peercoin/peercoin/commit/67db90913ecd6afebd7d570fa228c316419b8c9a (for 0.8)
 * https://github.com/peercoin/peercoin/commit/5d16567cbc1aa74faead47de143ee259d6539a9d (for 0.9)

## Version 0.7 (Jan 22, 2019):

ProtocolV07 activation time:

https://github.com/peercoin/peercoin/commit/42e1190ff01da8d032f8930c0be9fb4018962b6e

### rfc 7 (part of ProtocolV07)

Round transaction fees up to 0.001
-> decreased minimal transaction fee to one millixpc for 100 bytes, keeping fee of ten millixpc for 1000 bytes.

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0007-round-transaction-fees-up-to-0.001/0007-round-transaction-fees-up-to-0.001.md

 * Commit: https://github.com/peercoin/peercoin/commit/1dbbf13a27c5afb11c18c27c5bd6cf3d07e0077e

Related commits for 0.7.x:

 * https://github.com/peercoin/peercoin/commit/0f446ced2010f4dc4dd026d256d402d3785c599f
 * https://github.com/peercoin/peercoin/commit/90a9849169814b34111b6aa00ec1e6a257cfd277 (gui)
 * https://github.com/peercoin/peercoin/commit/9b257d7d308746a5af150646e3e0d8dc7a76e51a
 * https://github.com/peercoin/peercoin/commit/2fd2ddcfe415a982d95b71d245683b1e10cb42f3
 * https://github.com/peercoin/peercoin/commit/78714a0b6d3f87dd24ae50d8b316f9c82d177899
 * https://github.com/peercoin/peercoin/commit/5473d94f8df15bdf41ede8e2820f5cca4cf43a46


Related later commits:

 * https://github.com/peercoin/peercoin/commit/a123f91ef0f14cc4e94ba604d4c0dff32fb8d6c1 (for 0.8, leaves minimum tx amount at value before v7)
 * https://github.com/peercoin/peercoin/commit/a4053f070a7c8ee016609e2d72897ce554df5657 (for 0.10)


### rfc 8 (NOT assigned to protocol version)

-> increased max op_return size to 256 bytes. Seemingly this is not only a policy change, also a protocol-breaking change, and as it isn't tied to a version it has to be reverted for security. SLM anyway has an own OP_RETURN max size policy which must be kept.

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0008-increase-op-return-size-limit/0008-increase-op-return-size-limit.md
 * Commit: https://github.com/peercoin/peercoin/commit/7df0bbb2a5601edc738ccf2b0d63f682e5cd6348

## Version 0.8 (rebase to BTC 0.16) (Feb 8, 2020)

Changes marked as part of BTC16 are activated at the following timestamp variables:

nBTC16BIPsSwitchTime / nBTC16BIPsTestSwitchTime

(see: https://github.com/peercoin/peercoin/commit/3cf0aae4e1019d5b290ecfc3807a7cccf63122a7)

Variable IsBTC16BIPsEnabled enables the functionality at these timestamps, seemingly the same way like the "IsProtocolVxx" variables for the Peercoin-specific changes.

NOTE: 0.8.0 to 0.8.5.0 seems to be betas and RCs, 0.8.5.1 is first release kept of this.

History before 0.8.1 beta: (with part of the 0.16 BTC changes)
https://github.com/peercoin/peercoin/commits/master?after=b3ccae5bc8ff244c94eb5dd7a66debef241fca62+8749&branch=master&path%5B%5D=src&qualified_name=refs%2Fheads%2Fmaster

### compact blocks support (BIP152) with upgraded protocol version to 70015

(Not totally sure if this is this commit. Probably also part of the BTC16 changes. Not clear to me if this is protocol-breaking.)

 * (Likely commit): https://github.com/peercoin/peercoin/commit/2caf81a595f1a8d85441e8e5bbe59e5824ecf5b6

### rfc 6 (part of BTC16 changes)

- removing block signature for pow blocks as specified in rfc-0006

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0006-remove-pow-block-signature/0006-remove-pow-block-signature.md
 * Commit: https://github.com/peercoin/peercoin/commit/38209b49a844e5e7fd5082a5f4e4eb1c702a8ca4
(tied to IsBTC16BIPsEnabled)
 * Related: https://github.com/peercoin/peercoin/commit/68d1b058d4b022fb09a617771a883eb04ef080d7

### Segwit (part of BTC16 changes)

- BIPS 62, 68, 112, 113, 141 (this is probably Segwit.)

PPC-specific Commits related to Segwit in 0.8:

 * https://github.com/peercoin/peercoin/commit/112f827929999bbe5109f45d81123be9ac13d2a8 (probably related)
 * https://github.com/peercoin/peercoin/commit/94a5a378b473668e0e368c0f2446f9455b400726
 * https://github.com/peercoin/peercoin/commit/9718292cf2197c310f7618dc18330b521b1ea3b6
 * https://github.com/peercoin/peercoin/commit/c3f808ceb017c30b7b4db749f66b0b35041135b1

Segwit-related later commits:
 * https://github.com/peercoin/peercoin/commit/5f9537b2d9d1af80431870d77814d93f621e83cb (bech32m, v0.10)
 * https://github.com/peercoin/peercoin/commit/cf18ac9665a13ea701f4410287e6ad10ae1f1c30 (bech32m, v0.10)
 * https://github.com/peercoin/peercoin/commit/1a4e88e0e885cfcb91196840a958e7c9fa09c3b5 (bech32m, v0.10)
 * https://github.com/peercoin/peercoin/commit/3fa3a149593c54826831dc2c83bc291c85c6af2a (lets Segwit txes mint again, was banned before.)


### add SCRIPT_VERIFY_LOW_S verification after the fork (part of BTC16 changes)

 * Commit: https://github.com/peercoin/peercoin/commit/8a3f5730a862967397126f0cbd09bee46b5ce1a2
 * Related (before): https://github.com/peercoin/peercoin/commit/615d0b4297b7a93075d0144fc2afc36627262c95

## Version 0.9 (May 15, 2020)

### rfc11: PoS inflation change (part of ProtocolV09)

(This RFC was rejected in its original state, but the commits below implemented an updated version 2 years later. Probably related to RFC18, see below.)

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0011-pos-inflation-adjustment/0011-pos-inflation-adjustment.md
 * Commit: https://github.com/peercoin/peercoin/commit/45c8634c6dcb5558c2368ffc862557cbdd615b94
 * Related commit: https://github.com/peercoin/peercoin/commit/332a8f14f837af46427723cba0a6c6ecb67c96a9

### rfc19 (part of ProtocolV09)

pow spacing fix

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0019-pow-block-spacing/0019-pow-block-spacing.md
 * Commit: https://github.com/peercoin/peercoin/commit/7229a8420125e8814fad227005decf9e8896efa7

### rfc18 (part of ProtocolV09)

pos rewards adjustment

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0018-pos-reward/0018-pos-reward.md
 * Commit: https://github.com/peercoin/peercoin/commit/d7c67b0c568750d92ba89fba5c811c1aa86eb9d2

=> this is the biggest part of the new PoS reward system of Peercoin 0.9+

### rfc17 (part of ProtocolV09)

limit effective coinage to one year

=> apparently this was removed in commit introducing rfc18 (see above)

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0017-coinage-limit/0017-coinage-limit.md
 * Commit: https://github.com/peercoin/peercoin/commit/8cd199e6740fc0b6b3ec8dff09d7cf86abe35258

### rfc15 (part of ProtocolV09)

reduce time drift

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0015-time-drift/0015-time-drift.md

Commits:
 * https://github.com/peercoin/peercoin/commit/115b9206f9d50cd1afa3a8ce6fb5522619554ae0
 * https://github.com/peercoin/peercoin/commit/9cffccb6fbc6aac76f28b6343a075e4cd097987a
 * https://github.com/peercoin/peercoin/commit/ccc1d7413c25b12252125c65d04b4f0683ae4289

Probably related:
 * https://github.com/peercoin/peercoin/commit/d3df5b51d855a17d1029ee502b6437271b0f42b5


## Version 0.10.4 (first 0.10 release, Aug 1, 2021)

This is the first version based on BTC 0.20. Probably no protocol-breaking changes.

Here starts the 0.20 BTC rebasing:

https://github.com/peercoin/peercoin/commits/master?after=b3ccae5bc8ff244c94eb5dd7a66debef241fca62+7209&branch=master&path%5B%5D=src&qualified_name=refs%2Fheads%2Fmaster

## Version 0.11 (Oct 2, 2021)

### rfc14 (part of ProtocolV10)

- transaction version 3 format that omits nTime for Transactions (the timestamp is now taken from the block):

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0014-transaction-timestamp/0014-transaction-timestamp.md

Related commits:

 * https://github.com/peercoin/peercoin/commit/eba38d501116c1965fc1325f8efeb1f4421caed5
 * https://github.com/peercoin/peercoin/commit/2f3637c9f416338e4045c3e32c533cce4a57c3e9
 * https://github.com/peercoin/peercoin/commit/6634d41bbb47fc1b2938987cbd263060daa052f2
 * https://github.com/peercoin/peercoin/commit/fd918a5e00edd39fc20a1ec5328cf951d81824eb
 * https://github.com/peercoin/peercoin/commit/466b2e1d9b437c4d495721830a425c5efb5d1b0a
 * https://github.com/peercoin/peercoin/commit/8bf41ac10ae1e2ea9d6b8e790b35e8acf8b438b2
 * https://github.com/peercoin/peercoin/commit/b7f7fe3d0c1d75cb69e89d8df02c52bd5555221b (policy change where v3 transactions are only standard after ProtocolV10 switch).

Setting tx v3 as standard:
-> IMPORTANT: this has to be reverted, as SLM doesn't know Transactions v3, and this change is not tied to ProtocolV10 as it seems!

 * Commit: https://github.com/peercoin/peercoin/commit/c9a1a0d94545fdace81414f929801603039247bf

### rfc22 (NOT assigned to a protocol version)

limit pow rewards to 50ppc per block

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0022-pow-reward-cap/0022-pow-reward-cap.md
 * Commit: https://github.com/peercoin/peercoin/commit/67183c26f389337915504173498654975439313c
 * Related (fix): https://github.com/peercoin/peercoin/commit/a4397e61ab580e322c2dcb36caf80d75228ee480

=> anyway the block rewards have to be adapted to SLM's scheme.

## Version 0.12 (Jan 30 2023)

(rebase to BTC 0.23)
IsProtocolV12 variable contains the protocol changes.
Protocol switch time change is here:
https://github.com/peercoin/peercoin/commit/a84ac456a9e8b67b0fbd01ddfd9e9fafac6f4a53

First commit of 0.23 rebase:
https://github.com/peercoin/peercoin/commit/f73cb45501fd5d90ca247c90d0f61c0be1acb1b2
access commits before: https://github.com/peercoin/peercoin/commits/master?after=b3ccae5bc8ff244c94eb5dd7a66debef241fca62+4094&branch=master&path%5B%5D=src&qualified_name=refs%2Fheads%2Fmaster

### Taproot activation

Allow Taproot only after fork time (ProtocolV12) => this is actually a change to keep, so we can set ProtocolV12 switch time to a non-reachable timestamp.

 * Commit: https://github.com/peercoin/peercoin/commit/e0c6bc24843c4fe8980ce92b0185678f9b69e7e7

### rfc20 (part of ProtocolV12)

reduces pow difficulty on new pos blocks if pow block overdue

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0020-pow-difficulty-on-pos-blocks/0020-pow-difficulty-on-pos-blocks.md
 * Commit: https://github.com/peercoin/peercoin/commit/38e939ee6fc78c491798ba97ebb80161067dd8b3

### rfc5 (part of ProtocolV12)

prunes 0 value outputs from utxo set

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0005-unspendable-zero-outputs/0005-unspendable-zero-outputs.md
 * Commit: https://github.com/peercoin/peercoin/commit/9ba303d00459344a667e5404732d9df256da63f9

=> could be a related bugfix: https://github.com/peercoin/peercoin/commit/b6990117b4c34c55fae04ffe4dfccfc448081636

## 0.12 minor versions:

### Update nMinimumChainWork and defaultAssumeValid (0.12.3)

- file: chainparams.cpp
-> These variables are requiring a certain chain work (nMinimumChainWork) and a block which is valid by default (defaultAssumeValid). They must be reset for Slimcoin. DefaultAssumeValid should be set to a block close to the upgrade.
Explanation is here: https://bitcoin.stackexchange.com/questions/57121/new-params-of-chainparams-cpp-what-put-on-them-and-how-generate

(see also pull request: https://github.com/peercoin/peercoin/pull/690)

# Changed policy rules

**Policy rules** are rules set by each node to determine which transactions are considered "standard" and will be relayed to other nodes. The listed changes below change the default policy, so they may have big implications in which transactions get accepted or not. It is perhaps better to revert these changes, to ensure all clients have the same default values until these changes are discussed.

## Version 0.9

### fix max OP_RETURN relay size (policy change)

 * Commit: https://github.com/peercoin/peercoin/commit/acec3523b91bfe58f1a20df4a399191dc1483a22

## 0.12 minor versions:

### RFC 27

rfc-27 witness script size rule (a maximum script size for witness is set, probably anti-spam rule). This anyway seems to affect only Segwit transactions so it won't be enabled until nBTC16BIPsSwitchTime is reached.

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0027-max-witness-size-policy/0027-max-witness-size-policy.md
 * Commit: https://github.com/peercoin/peercoin/commit/f321f6ad0e29b76e6b506bc01c17b75672e73d4e

# Other non-breaking (but important) changes

Other changes are included in the list which also may have significant side effects. Probably they won't have to be reverted though.

## Version 0.6

### Optionally disable checkpoints

Sync checkpoints are disabled in SLM, so this has to be looked at; anyway later PPC dropped them too.

### Reverting to previous behaviour: "Make proof of stakes valid on spent outputs"

Switch to Bitcoin 0.8 (PPC 0.6 major change) seems to have broken PoS processing, so this commit enables the functionality again. Do not revert.

 * Commit: https://github.com/peercoin/peercoin/commit/d6f6f5cd7e704d25a78d443b6d1fdf77f77a391a

### 0.6 minor releases

Refuses to create mints with zero reward. (0.6.1)

## Version 0.8

### HD wallet support

HD wallet support (BIP 32)

### prevent dust outputs for change

 * Commit: https://github.com/peercoin/peercoin/commit/0788f17c2b50275c4b454c54bfa5fac52487f808

## Version 0.10 (rebase to BTC 0.20):

### removed alerts subsystem

 * Commit: https://github.com/peercoin/peercoin/commit/f118ef66b368c3758c681dd126859298e141e0fc

### removed sync checkpoints residue

 * Commit: https://github.com/peercoin/peercoin/commit/6b43fbd24dc95f8103008d80661e2f419a6b48f4

### return PruneBlockIndexCandidates code (perhaps not that important)

 * Commit https://github.com/peercoin/peercoin/commit/4303757c2e7346e3d2fbac90d4681f74d208df26

## Version 0.11

### make splitting coins during minting optional (probably non-breaking, but introduces a new functionality, so check implications!)

 * Commit: https://github.com/peercoin/peercoin/commit/9507fa48257e6fd21b35cb29d823af386625bd98

## 0.11 minor versions:

### demote duplicity of stake

 * Commit https://github.com/peercoin/peercoin/commit/4d03d00a3bb475f429171d842c27c849623800ca

### Rework overriding of transaction version (0.11.5)

 * Commit: https://github.com/peercoin/peercoin/commit/de2da9592c2d5d20368b61e299b95f949800b299
 * Related: https://github.com/peercoin/peercoin/commit/7ad6b3e1b2a8d6d1df217730bd785fd913dd34e9

### allow usage of presigned coinstakes (0.11.7)

 * Commit: https://github.com/peercoin/peercoin/commit/d6910310ba5e45015bf2291c77df70c3bb4b3fc0
 * Related: https://github.com/peercoin/peercoin/commit/f07f322f60e0875fe0b18c4ce44dfa19276298b8

## 0.12 minor versions:

### RFC 23

This seems not protocol-breaking, it's a way to burn coins with Taproot. No commit references it, it may not even need software changes.

 * RFC: https://github.com/peercoin/rfcs/blob/master/text/0023-pay-to-provable-unspendable-tag/0023-pay-to-provable-unspendable-tag.md => way to burn coins without having to pollute UTXO set.