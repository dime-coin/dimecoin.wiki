1. [Install the wallet](#1-install-the-wallet)
2. [Start the wallet](#2-start-the-wallet)
3. [Use your wallet](#3-use-your-wallet)

## 1. Install the Wallet
Download the windows installer that fits your system architecture form the link below
<p>
<a href="https://github.com/dime-coin/dimecoin/releases/download/1.10.0.1/dimecoin-1.10.0.1-win32-setup.exe">32bit Windows Setup 1.10.0.1</a> <br>
<a href="https://github.com/dime-coin/dimecoin/releases/download/1.10.0.1/dimecoin-1.10.0.1-win64-setup.exe">64bit Windows Setup 1.10.0.1</a> </p>
and run the installer confirming all the required steps.
<br/>
<br/>

* Please notice that you may get an **unrecognised application** warning from Windows, just click _More informations_ and then click _Run anyway_. Or you get a warning about an "Unknown application author", just confirm it.
* Please notice that in rare cases some **antivirus** software may report an alert: that is a false positive, indeed the coin mining feature, which was already unused in previous versions, has been removed.

## 2. Start the wallet
If you have not started the wallet yet, you can do it by double clicking the Dimecoin icon on your desktop. The wallet will start looking for network nodes: after a couple of minutes the "Syncing process" will start:

<a href="https://raw.githubusercontent.com/halfirish83/dimecoin/master/wiki/installing-wallet-windows/wallet-syncing_explained.jpg">
<img src="https://github.com/halfirish83/dimecoin/blob/master/wiki/installing-wallet-windows/wallet-syncing_explained.jpg" Width="100%"/> </a>

The syncing process requires the whole blockchain to be downloaded from the other nodes of the network. It starts slow but then gets faster after some time, nevertheless that may require a long time (even 1 day or more) depending on your internet download speed and CPU power. 

## 3. Use your wallet
Start the wallet by double clicking the icon on the desktop: wait for wallet to load and/or index the blockchain on the disk (**this may take several minutes** if you just downloaded the blockchain from previous point 3). After the wallet is started, it will sync the blockchain with the most recent transactions that happened since you last started it.
Your wallet will eventually show you the most updated value for your balance and the full history of your transactions. You can now start sending and receiving your DIME!

You may be interested also in:

[Speed up the syncing process](https://github.com/dime-coin/dimecoin/wiki/Speed-up-the-syncyng-process)

[Update network nodes](https://github.com/dime-coin/dimecoin/wiki/Speed-up-the-connection-to-network-nodes-(dimecoin.conf))