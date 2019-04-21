![](https://i.imgur.com/xkrCO5L.png)

This is for a single masternode, on a Ubuntu 16.04 64 bit vps. It will be controlled from the wallet on your local computer (Control wallet). The wallet on the the VPS (Remote wallet).


****First requirements:****

15,000 WOLFX
A main computer (an everyday computer) – This will run the control wallet, hold your collateral 15,000 WOLFX and can be turned on and off without affecting the masternode.
Masternode Server (VPS/will run 24hrs 7 days)
A unique IP address of your VPS 

****Configuration****

1 
Using the control wallet, enter the debug console (Tools > Debug console) and type the following command:
``masternode genkey ``(This will be the masternode’s privkey. We’ll use this later save it)

2
 Using the control wallet still, enter the following command:
``getaccountaddress chooseANYName4urWolfXMasterNode``

3
 Still in the control wallet, send 15,000 WOLFX to the address you generated in step 2. You can verify this when you paste the address into the “Pay To:” field, the label will autopopulate with the name you chose”, also make sure this is exactly 15,000 WOLFX; No less, no more.)


4
 Still in the control wallet, enter the command into the console:
``masternode outputs``
 (This gets the proof of transaction of sending 15,000WFX)

5
 Still on the main computer, go into the WOLFX data directory, by default in Windows it’ll be
%Appdata%/Roaming/WOLFCore

or Linux cd .wolfcore  
~

6
 Find masternode.conf and add the following line to it:

 <Name of Masternode(Use the name you entered earlier for simplicity)> <Unique IP address>:12110 <The result of Step 1> <Result of Step 4> <The number after the long line in Step 4>

``Example: mn1 127.0.0.2:12110 93HaYBVUCYjEMeeH1Y4sBGLALQZE1Yc1K64xiqgX37tGBDQL8Xg 2bcd3c84c84f87eaa86e4e56834c92927a07f9e18718810b92e0d0324456a67c 0``

Substitute it with your own values without any “< >”

****VPS Remote wallet install****

7
 Install the WOLFX wallet onto your masternode vps.
Details on how can be found in the Wiki https://github.com/wolfxpack/wolf/wiki/daemon-Installation

8
 Now on the masternodes, find the WOLFX data directory here.(Linux: ~/.WOLFCore)
``cd .wolfcore``

9
 Open the Wolf.conf by typing 
__nano wolf.conf__

``rpcuser=randomusername``

`` rpcpassword=randompassword``

`` rpcallowip=127.0.0.1``

 ``server=1``

 ``daemon=1``

 ``logtimestamps=1``

`` maxconnections=256``

 ``masternode=1``

`` externalip=your unique public ip address``

 ``masternodeprivkey=``

 
****change rpcuser and rpcpassword with anything different and unique ****

10
 to exit the editor press 
__Ctrl & x 
press y  
press enter__

****Start your masternode****
11
  you need to start these things in this order;
– Start the daemon client in the VPS. First go back to your installed wallet directory, 
``cd ~/Wolf/src``
and then start the wallet using 
``./Wolfd``

–**** From the Control wallet debug console****
``startmasternode alias false <mymnalias>``

where <mymnalias> is the name of your masternode alias

****The following should appear:****
“overall” : “Successfully started 1 masternodes, failed to start 0, total 1”,
“detail” : [
{
“alias” : “<mymnalias>”,
“result” : “successful”,
“error” : “”
}

– ****Back in the VPS (remote wallet), start the masternode****
``./Wolf-cli startmasternode local false``

– A message “masternode successfully started” should appear

12 
****Use the following command to check status:****

``./Wolf-cli masternode status``

****You should see something like****

{
“txhash” : “334545645643534534324238908f36ff4456454dfffff51311”,
“outputidx” : 0,
“netaddr” : “45.11.111.111:12110”,
“addr” : “w6fujc45645645445645R7TiCwexx1LA1”,
“status” : 4,
“message” : “Masternode successfully started”
}