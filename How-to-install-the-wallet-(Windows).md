## 1. Download the wallet software
Download the windows release form the link below and unpack the files into your favourite folder
<p>
<a href="https://github.com/halfirish83/builds/raw/master/1.7.0.2/Windows/Dimecoin-Qt-1.7.0.2.rar">Download the Windows release</a> </p>

## 2. Add network nodes
> **Note**: When you start the wallet application for the first time, please allow it to bypass the Windows Firewall if the notification dialog appears.

Start the wallet application by double clicking on the file **dimecoin-qt.exe** so that the data folder gets created in <p>
`C:\Users\YourUserName\AppData\Roaming\Dimecoin` 
</p>
<img src="https://github.com/halfirish83/dimecoin/blob/master/wiki/installing-wallet-windows/wallet-syncing.jpg" height=300 />
<br/>
then close the wallet application (no need to wait for the syncing process) and copy the the updated **dimecoin.conf** file (link below) into the the data folder<br/><br/>
<p><a href="https://github.com/halfirish83/builds/blob/master/dimecoin.conf">dimecoin.conf</a> (right click->Save as)</p>

<img src="https://github.com/halfirish83/dimecoin/blob/master/wiki/installing-wallet-windows/datafolder.jpg" width=600/>

## 4. Download the blockchain - optional
When you start the wallet software the blockchain download process will begin. Downloading and computing the whole blockchain may take up to 2 days (depending on your internet download speed and CPU power). To speed up the process you may want to download a recent snapshot of the blockchain from the link below:
<p>
<a href="https://drive.google.com/open?id=1Pl5JtdunzMMDMTUZ0Z5wyeTGdpqekh2U">Snapshot of the blockchain</a>
</p><br/>
Just unpack the file into the data folder (see previous section 2) replacing existing folders.<br/>
<img src="https://github.com/halfirish83/dimecoin/blob/master/wiki/installing-wallet-windows/datafolder-blockchain.jpg" height=300/>

## 5. Start the wallet
Start the wallet again by double clicking on **dimecoin-qt.exe**. If you skipped the step 4. the wallet will start the "Syncing process", that requires the whole blockchain to be downloaded and computed in the data folder and may require up to two days. If you downloaded a snapshot of the blockchain from point 4 (or you are just restarting the syncing after it was interrupted) then it will take several minutes to rebuild the indexes, just wait. When the wallet starts it will begin syncing with the latest blocks which have been added to the blockchain after the snapshot you got in your data folder. 
At this point you can still use your wallet to receive coins (and send coins if the syncing process reached the poin ti time where you received some coins).

## 6. Use your wallet
After the syncing process is over your wallet shows you the most updated values for your available and unconfirmed coins, and the full history of your transactions.  
You can now start sending and receiving dime.