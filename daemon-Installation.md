# Wolfx Daemon

``
sudo apt-get install software-properties-common``

``sudo add-apt-repository ppa:bitcoin/bitcoin``

 ``sudo apt-get update``

 ``sudo apt-get install libdb4.8-dev libdb4.8++-dev``

 ``sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils``

``sudo apt-get install libboost-all-dev``

 ``sudo apt install libminiupnpc-dev``

``sudo apt-get install libzmq3-dev``

`` sudo apt-get install libqrencode-dev``

``git clone https://github.com/wolfxpack/wolf.git``

``cd wolf``

`` ./autogen.sh``

 ``./configure``

`` make``

``cd src``

 ``./wolfd``  (Do below step before running ./wolfd or start stop with ./wolfd and then ./wolf-cli stop   then go to wolf.conf which will be in root directory cd .wolfcore 


****Make sure to cd .wolfcore  and then nano wolf.conf****
  
rpcuser=randomusername

rpcpassword=randompassword

rpcallowip=127.0.0.1

server=1

daemon=1

logtimestamps=1

maxconnections=256

masternode=1

externalip=your unique public ip address

masternodeprivkey=

![](https://i.imgur.com/xkrCO5L.png)