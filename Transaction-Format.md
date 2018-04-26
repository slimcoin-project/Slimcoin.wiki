The **Slimcoin transaction format** is based on Peercoin's format.

A transaction is normally displayed in hex format; you can decode it into a human-readable (JSON) format with the *decoderawtransaction* command. The *createrawtransaction* command only supports a very basic transaction format. If you want to create more complex types (e.g. OP_RETURN, contracts, etc.) or want to read transactions from the raw blockchain data, you must bother with the hex format.

(This is a draft, so it may contain errors or imprecisions.) 

## A transaction - byte by byte

### First part - common to all transactions
* **Transaction version** (8 bytes, reverse order). It is currently 01000000
* **Transaction nTime** (8 bytes)
* **Number of inputs** (1 byte)
### Second part - one by input
* **Transaction output hash** (reversed) (32 bytes)
* **Number of transaction output** (4 bytes)
* **Script length** (1 byte)
* **Script** (variable length, defined in previous item)
### Third part - common to all transactions
* **Sequence** (8 bytes) (seems to be not used currently, will mostly be FFFFFFFF )
* **Number of outputs** (2 bytes)
### Fourth part - one by output
* **Value** (8 bytes, reversed). Take into account that Slimcoin's "granularity" is 0.000001 SLM and not 0.00000001 and that consensus enforces a minimum of 0.01 SLM (plus a 0.01 SLM/kB transaction fee) per output.
* **Scriptsig length** (1 byte)
* **Scriptsig** (variable length, defined in the previous item)
### Fifth part - common to all transactions
* **Block locktime** (8 bytes)

## Credits

This article is based on the [Anatomy of the Genesis Block](http://slimco.in/anatomy-genesis-block/) of the Slimcoin homepage, by Graham Higgins, and [Bitcoins the Hard Way](http://www.righto.com/2014/02/bitcoins-hard-way-using-raw-bitcoin.html), by Ken Shirriff, and own investigations.