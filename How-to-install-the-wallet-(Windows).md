1. [Install the wallet](https://github.com/halfirish83/dimecoin/wiki/How-to-install-the-wallet-%28Windows%29/_edit#1-install-the-wallet)
2. [Start the wallet](https://github.com/halfirish83/dimecoin/wiki/How-to-install-the-wallet-%28Windows%29/_edit#2-start-the-wallet)
3. [(Optional) Speed up the syncing](https://github.com/halfirish83/dimecoin/wiki/How-to-install-the-wallet-(Windows)#3-optional-speed-up-the-syncing-process)
4. [Use your wallet](https://github.com/halfirish83/dimecoin/wiki/How-to-install-the-wallet-%28Windows%29/_edit#4-use-your-wallet)

## 1. Install the Wallet
Download the windows installer form the link below
<p>
<a href="https://github.com/halfirish83/builds/raw/master/1.7.0.2/Windows/SetupDimecoin_1.7.0.2.exe">Windows Setup 1.7.0.2</a> </p>
and run the installer confirming all the required steps.
<br/>
<br/>

* Please notice that you may get an **unrecognised application** warning from Windows, just click _More informations_ and then click _Run anyway_. Or you get a warning about an "Unknown application author", just confirm it.
* Please notice that in rare cases some **antivirus** software may report an alert: this is due to a coin mining feature that of the wallet: that is a false positive, indeed that feature is not used by the software and has been left there to be considered for later removal.

## 2. Start the wallet
If you have not started the wallet yet, you can do it by double clicking the Dimecoin icon on your desktop. The wallet will start looking for network nodes: after a couple of minutes the "Syncing process" will start:

<a href="https://raw.githubusercontent.com/halfirish83/dimecoin/master/wiki/installing-wallet-windows/wallet-syncing_explained.jpg">
<img src="https://github.com/halfirish83/dimecoin/blob/master/wiki/installing-wallet-windows/wallet-syncing_explained.jpg" Width="100%"/> </a>

The syncing process requires the whole blockchain to be downloaded from the other nodes of the network. It starts slow but then gets faster after some time, nevertheless that may require a long time (even 1 day or more) depending on your internet download speed and CPU power. 

## 3. [Optional] Speed up the syncing process
To speed up the syncing process, you may want to download a recent snapshot of the blockchain from the link below: Just copy the file into the dimecoin data folder located at `C:\Users\[YourUser]\AppData\Roamig\Dimecoin`, **close the wallet application** and extract the package (confirm overwriting existing files).
<p>
<br/>
<a href="https://drive.google.com/open?id=1Pl5JtdunzMMDMTUZ0Z5wyeTGdpqekh2U">Snapshot of the blockchain </a>(Rar archive - <a href="https://www.win-rar.com/fileadmin/winrar-versions/winrar/wrar550.exe">get WinRar here</a>)<br/>
<a href="https://drive.google.com/open?id=1WrI59Dl_0_bZegfk1aSjrk62hBbHy-oT">Snapshot of the blockchain</a> (self extracting archive)
</p><br/>

## 4. Use your wallet
Start the wallet by double clicking the icon on the desktop: wait for wallet to load and/or index the blockchain on the disk (**this may take several minutes** if you just downloaded the blockchain from previous point 3). After the wallet is started, it will sync the blockchain with the most recent transactions that happened since you last started it.
Your wallet will eventually show you the most updated value for your balance and the full history of your transactions. You can now start sending and receiving your DIME!