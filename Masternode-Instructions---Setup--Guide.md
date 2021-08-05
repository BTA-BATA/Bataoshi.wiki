
###  Masternode collateral is 10 000 BTA
###  MN collateral needs 15 confirmations to start MN

# Getting started

Be aware, you are setting up a Masternode on a remote server, and keeping your BTA on a local PC.
Your BTA is never in danger from the remote server.
**NOTE: Always do a backup of your WALLET.DAT if you have BTA on your computer.**

## Cold Wallet Setup

1) Start your Bata wallet

2) Make sure your wallet is fully synced

3) Go to Help > Debug window > Console and create MN address with below command, you can give your MNaddress any suitable name. This guide will specify MN1: A Legacy address is compulsory!!!

`getnewaddress "MN1" "legacy"`

4) Generate a private key for your masternode, then save it in a text file, you will need it later:

`masternode genkey`

5) Send collateral to your masternode wallet. It can be sent with the GUI or use the command below. “False” means do not subtract transaction fee from the amount sent. Wait for 15 confirmations.

`sendtoaddress "your masternode address" false`

6) You can check if you received the collateral sent with following command:

`getreceivedbyaddress "your masternode address"` 

7) For security reasons it’s recommended to encrypt your wallet with a password, make sure you remember the password or save it in a safe place as all the coins will be lost if you lose your password.

`encryptwallet "passphrase" `

There is a current bug when you try to send coins from encrypted wallet, it just won’t unlock. We are working hard to fix it. Temporarily you can go to Help > Debug window > Console and type the following temporarily: (60 is 60 seconds)

`walletpassphrase "passphrase" 60  `

8) In the debug console enter the following to get the output. Save it into that same text file you saved the private key. It’s your TX_ID and TX_INDEX, {‘TX_ID”:”TX_INDEX”}

9) Edit your masternode.conf file:

_*Windows: C:\Users\\Appdata\Roaming\Bata , you can also use path %AppData%\Bata in Explorer_
_*Mac: ~/Library/Application Support/Bata_
_*Linux: ~/.Bata_

`# Masternode config file`
`# Format: alias IP:port masternodeprivkey collateral_output_txid collateral_output_index`
`# Example: mn1 127.0.0.2:9468 7y9mBodVbq5nytRyZNg169ABTeKffDNqekCPiXKWGP2ZYDRHYbk ddaa0ebeed10aef980adbf9579718aed85b533eb5816adde661221f656382dd6 0`
`Format your masternode information and save the file. You can get your IP from the next step.`
`MN_ALIAS VPS_IP:9468 MN_PRIVKEY TX_ID TX_INDEX`

10) Open up an SSH Client (Putty) then log in to your VPS as root. You need to run an Ubuntu 16.04/18.04 VPS

11) Autoinstall Bata masternode. You could omit all these options if you only want to install the Bata masternode without starting it and without sentinel. Sentinel can be installed later by adding “-s 1” after ./masternode.sh

12) The script will also cater for easy masternode and sentinel updates.

a. The release is required and the script won’t go ahead without a release specified. Copy the latest release from the “Install Script Help”

`wget https://raw.githubusercontent.com/BTA-BATA/Bataoshi/0.17/masternode.sh`
`chmod 755 masternode.sh`
`./masternode.sh -r v0.17.1.17 -s -n `

13) Follow through the steps and supply the script the Masternode Private Key when it prompts for it.

![](https://bata.digital/wp-content/uploads/2021/08/Enter-your-Masternode-Private-Key.png)

14) After the script completed you can copy the details that was generated with the script and save it in the Notepad doc with your other info you saved. 

15) Run the following command to check the masternode status:

`bash /var/lib/bata/bata.menu.sh`

– Start the masternode if the status is in a stopped state
– Check the running state of the bata service
– Run -getinfo on the masternode to see the sync status etc.
– Edit the masternode config file
– Check the masternode start status
– Check masternode sync status (to be used with sentinel later on)

16) If the masternode is fully synced by comparing the local wallet and “Run Masternode GetInfo” blocks count you can complete the rest of the setup on the local/desktop wallet with sentinel later on)

a) Go to your cold/desktop wallet and go to Settings > Options > Wallet and tick the boxes for “Enable Coin Control” and “Show Masternode Tab”
then close the wallet so changes can take effect. Open it again so the masternodes.config file can load. Click on the “Send Tab” then click inputs and right click on the MN wallet and click “Unlock unspent”

b) Now click on the “Masternode Tab”, right click on your masternode and click “Start Alias” and confirm.

c) Go back to the VPS and run “Get Masternode Status”, the status should have changed to Masternode Started.

17) The script created a new user called bata, you already changed the password for the account but can run the following command if you want to change the password again.

`passwd bata`

18) Now go back to your VPS and run this command to make sure you installed the latest version.
 
`batad -version`
