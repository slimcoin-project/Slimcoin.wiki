# Setting up a testnet node

This guide explains how you can setup a Slimcoin testnet node on the command line on Unix/Linux systems, e.g. on a server or VPS.

If you already have a Slimcoin mainnet node on the computer where you want to operate your Testnet node, you can skip the first parts and go straight to the section **Testnet setup**.

## Preparations and installation

1. Install dependencies. They're listed [in this article](https://github.com/slimcoin-project/Slimcoin/blob/master/doc/build-unix.txt) in the sections "Dependency Build Instructions" (detailed info provided for Debian/Ubuntu and Gentoo)
2. Go to the folder where you want to install the software. Git will create a "Slimcoin" subfolder where the whole package will be placed.
3. Download the software from Git (make sure you are on the "master" branch):

       git clone https://github.com/slimcoin-project/Slimcoin.git

   You can also use the latest [release](https://github.com/slimcoin-project/Slimcoin/releases) which however is older.

4. Compile the software:

       cd Slimcoin/src
       make -f makefile.unix

5. Go to your home directory. Create a Slimcoin data directory with the following shell commands:

       mkdir .slimcoin

**Note:** If you run the client without advancing to the steps described in "Testnet setup" it will create this folder automatically, but it won't be able to connect to other testnet nodes.

## Testnet setup

Go now to the folder you just created and create a configuration file:

    cd ~/.slimcoin
    touch slimcoin-testnet.conf

Open the textfile *slimcoin-testnet.conf* in a text editor.

First create an username and password. You can use any combination you like.

    rpcuser=YOUR_USERNAME
    rpcpassword=YOUR_PASSWORD

Then add the following entries, which will ensure communication with other nodes:


    rpcallowip=127.0.0.1
    rpcallowip=192.168.2.*
    rpcport=41685
    port=41684
    server=1
    daemon=1
    listen=1
    testnet=1


Finally add some known Testnet nodes. This step is important, as otherwise it's possible your client will fail to connect to a node in the network.


    addnode=144.76.64.49:41684
    addnode=130.255.73.170:41684


(**Note**: if you create a stable testnet node, please add your node's IP and port (default: 41684) to this list!)

Save the file in the **.slimcoin** folder. You're now ready to start Slimcoin Testnet.

(**Note**: If you only want to use the node for testnet, you can also use the default slimcoin.conf file. You have to ensure that the testnet=1 entry is present, and can then call the client simply with *./slimcoind*. However, if you want to use the node both in testnet and mainnet mode, a dedicated Testnet configuration file like explained in this guide is recommended.)

## Starting Slimcoin Testnet

Now start the Slimcoin client in testnet mode. Go to the folder where it was installed (originally YOUR_PATH/Slimcoin/src). Then type:


    ./slimcoind -conf=slimcoin-testnet.conf

The client will now create a folder **.slimcoin/testnet** where the blockchain, database and debug information will be stored.

**Note** It may be convenient to place the whole call inside a shell script:

    echo './slimcoind -conf=slimcoin-testnet.conf $1 $2 $3 $4 $5 $6' > slmtest.sh
    chmod +x slmtest.sh


You can then call slmtest.sh and it will automatically connect to Testnet. In the example above you can add up to 6 other options (e.g. -gen=1 for enabling mining). This allows you also to enter Slimcoin RPC commands in an easier way. An example:

    ./slmtest.sh getinfo

This gives you information about the state of the blockchain as viewed by your client. If you see, for example, that "connections" and "block" is stuck at 0 then there may be an issue with your connection or configuration file.

## Enable mining

If you want to permanently enable mining, the recommended way is to use the configuration file you created above (slimcoin-testnet.conf). Enter the following line:

    gen=1

You have to restart the client if it is running.

If you only want to mine for a short period, you can set mining on and off with the setgenerate command:

    ./slmtest.sh setgenerate true
    ./slmtest.sh setgenerate false

(if you didn't setup a shell script replace slmtest.sh by *./slimcoind -conf=slimcoin-testnet.conf*)

**Note**: The node will only mine blocks if it's connected to another node. With the **getinfo** command you can see basic data about your connection.