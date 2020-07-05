**Welcome to the Slimcoin wiki!**

**Slimcoin** is a energy-saving, fast-confirming and novel cryptocurrency. It's the first cryptocurrency using [Proof of Burn](https://en.bitcoin.it/wiki/Proof_of_burn) for block generation and currency distribution. Another highlight is the DCrypt algorithm, which is one of the most difficult algorithms to implement in an ASIC and suitable for CPU and GPU mining.

This wiki complements the [Slimcoin project web site](http://slimcoin.info) and contains user documentation and other information about the currency.

## Download

The current stable version is **v0.5**. Download the distinct versions at the **[Releases](https://github.com/slimcoin-project/Slimcoin/releases)** page. Or checkout the **[master](https://github.com/slimcoin-project/Slimcoin)** branch of the Slimcoin Github repo for bleeding-edge code.

A legacy version, v0.3.2, still works but already misses some newer features. For Windows, **[download it here](https://github.com/kryptoslab/slimcoin/releases/download/v0.3.2.1/slimcoin-qt.7z)**. For Linux, you should compile the source code ([Instructions](https://github.com/slimcoin-project/Slimcoin/blob/slimcoin/doc/build-unix.txt)). For productive use, download the [newest code of the v0.3.2 branch](https://github.com/slimcoin-project/Slimcoin/tree/fcefbc170c96cb5ee44d69f76024684861e7c112).

## Developers

Development in Slimcoin is open to everyone. If you want to participate with development, you can read the [Developer's Page](https://github.com/slimcoin-project/Slimcoin/wiki/Developers).

You can also browse the [Proposals section](https://github.com/slimcoin-project/Slimcoin/wiki/Proposals) if you want to contribute to the growth of Slimcoin's infrastructure or just need some inspiration.

## Documentation

[Transaction format](https://github.com/slimcoin-project/Slimcoin/wiki/Transaction-Format) - The Slimcoin transaction format is similar but a little bit different from Bitcoin's.

## What is Proof of Burn?

Proof of Burn is an energy-saving, long-term-investment-rewarding decentralized consensus mechanism [proposed by Iain Stewart as early as 2012](https://bitcointalk.org/index.php?topic=131139.0). Slimcoin is the first cryptocurrency to implement it as a block generation method and was created in May 2014 by an pseudonymous developer (he used the name "slimcoin" on Bitcointalk, "John Smith" on Github and "P4Titan" on Reddit).

## How does Proof of Burn work?

In Proof of Burn, you transfer coins to a unspendable address in exchange for a probability to find Proof-of-Burn blocks and get block rewards regularly.

You can describe Proof of Burn as *virtual mining*: For every coin you burn, you "buy" a virtual miner that has a *virtual hashrate* correlated to the cost of the burnt coins.

Thus the more coins you burn, the higher the chances you find Proof-of-Burn blocks. It's not necessary to burn all the coins together: your "score" (probability to find a block) will also rise when you burn coins periodically. 

This "score" is called _Effective Burnt Coins_. To avoid a disproportionate benefit for early adopters, after a participant burns coins, its Effective Burnt Coins value is lowered each block. It starts with 100% of the amount of coins burnt and decays until reaching zero in about a year. That means that you will have a long time to recover your destroyed coins via block rewards.

## Why Proof of Burn?

At a first glance, the idea of Proof of Burn can sound a bit unconventional. But the concept has advantages over both the Proof of Work and the Proof of Stake. It may be an element useful to reach one of the most challenging goals of a usable crypto-currency: relative **value stability**.

This is mainly because it rewards the long-time investments.

Short-time investors, e.g. those who want to participate in a pump-and-dump game, are largely responsible for the high volatility found in Bitcoin and other cryptocurrencies. This class of investors cannot benefit from the Proof of Burn algorithm. The PoB reward mechanism creates a steady, but comparatively slow income for investors. An investor can perfectly make profit burning Slimcoins, but he won't get his coins back immediately but after some time, not sooner than at least some weeks. One can say that in these weeks he is "backing" the value, because the burnt coins can't be sold (they are effectively removed from supply) and so they don't create selling pressure.

In contrast, with PoW cryptocurrencies short-term oriented miners often create artificial demand and - later - supply spikes, and in "high reward PoS cryptocurrencies" large stakeholders can get considerable amounts of currency units in a short time and sell them at the exchanges for fast profits. These trading strategies are not possible with Proof of Burn currencies.

There are possibly other effects that can stabilize value/price. For more information, read: **[The Magic of Proof of Burn](https://github.com/slimcoin-project/Slimcoin/wiki/The-magic-of-Proof-of-Burn)**.