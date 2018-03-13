# Variant to install SolarCoin node on Rock64 (Pine64 SBC)

### 1 - INSTALL SYSTEM ON ROCK64
Download xenial ubuntu from [ayufan-rock64](https://github.com/ayufan-rock64/linux-build/releases/download/0.5.15/xenial-minimal-rock64-0.5.15-136-arm64.img.xz)
Install on a beefy uSD card (16Gb is good) with [Etcher](https://etcher.io/)

### 2 - SSH INTO ROCK AND UPDATE SYSTEM
From a terminal in your machine :

    ssh rock64@your_rock64_ipaddress

For Rock64 the username/password: rock64/rock64, use this password and accept to save credentials on your keychain.
Update, upgrade and install dependencies:

    sudo apt-get update
    sudo apt-get upgrade -y
    sudo apt-get install autoconf libevent-dev libtool libssl-dev libboost-all-dev libminiupnpc-dev libdb-dev libdb4.8++ libdb5.3++-dev git hardening-includes rng-tools -y libleveldb1v5

About Swap: Comparing to the RPi3, in the Rock64 we have 4Gb, so no need for swapping, check it out:

    free -m

Modify rng-tools in the configuration file:

    sudo nano /etc/default/rng-tools

uncomment (remove the # symbol) from this line

    HRNGDEVICE=/dev/hwrng

CTRL+X, Enter & Y to save

Install libleveldb

    git clone https://github.com/google/leveldb.git
    cd leveldb/
Edit make file adding -fPIE on CFLAGS

    make
    sudo scp out-static/lib* out-shared/lib* /usr/local/lib/
    cd include/
    sudo scp -r leveldb /usr/local/include/
    sudo ldconfig
    sudo reboot  

** you will lose connection, thats ok, log back in to continue via ssh **

### 3- INSTALL SolarCoin:

    cd
    git clone https://github.com/jegb/solarcoin-legacy.git
    cd solarcoin-legacy/src
    sudo make -f makefile.unix -e PIE=1

NOTE:  This is going to take a some time, go and brew some nice coffee

    sudo strip solarcoind
    hardening-check solarcoind

The output should look like:

    Position Independent Executable: yes
    Stack protected: yes
    Fortify Source functions: yes (some protected functions found)
    Read-only relocations: yes
    Immediate binding: yes**

Now install the daemon system wide:

    sudo install -m 755 solarcoind /usr/local/bin/solarcoind

### 4- Start the SolarCoin daemon:
Launching this daemon complains lacking the configuration file:

    solarcoind

Error: To use solarcoind, you must set a rpcpassword in the configuration file:

    /home/rock64/solarcoin/src/solarcoin.conf

It is recommended you use the following random password:

    rpcuser=solarcoinrpc
    rpcpassword=**longpasswordhere**

(you do not need to remember this password)

If the file does not exist, create it with owner-readable-only file permissions.

NOTE  ** Creates a new directory  /home/rock64/.solarcoin  which will contain your wallet.dat and blockchain files **

Edit solarcoin.conf file now:

    cd .solarcoin
    sudo nano solarcoin.conf

Add these lines :

   addnode=162.243.214.120
   server=1
   daemon=1
   rpcuser=solarcoinrpc
   rpcpassword= ** enter a secure password **
   listen=1 

Hit CTRL+X, Y and Enter to save the file and launch service finally:

   solarcoind

5- SolarCoin status (use help to find all [commands](https://github.com/Scalextrix/SolarCoin-Raspberry-Pi-Node/blob/master/Useful-SolarCoin-Daemon-Commands.md)):

   solarcoind getinfo
   {
        "version" : "v2.1.8.0",
        "protocolversion" : 70005,
        "walletversion" : 60001,
        "balance" : 0.00000000,
        "newmint" : 0.00000000,
        "stake" : 0.00000000,
        "blocks" : 0,
        "timeoffset" : 0,
        "connections" : 0,
        "proxy" : "",
        "ip" : "0.0.0.0",
        "difficulty" : {
         "proof-of-work" : 0.00024414,
         "proof-of-stake" : 0.00024414
       },
        "coinsupply" : 33017974,
        "blocksperhour" : 0,
        "testnet" : false,
        "keypoololdest" : 1516548302,
        "keypoolsize" : 101,
        "paytxfee" : 0.00010000,
        "mininput" : 0.00001000,
        "errors" : ""
    }

**FEW NOTES:**
1)  Error: couldn't connect to server, it just means the program is still starting up, keep trying every 30 seconds until it works. If you have another instance of solarcoind running also throws an error.
2) IP address takes some time to show up, so 0.0.0.0 turns to your node as viewed by the network of other nodes and provided by your ISP public address.
3) Node needs to sync, the time to sync on my RPi3 was about 1 week.

That is it; you now have a SolarCoin functional node on your Rock64.  

### Other things you could do next:
* Secure your wallet, encryption
* Wallet moved to usb, usb auto-mount, regular backups with cronjob. Read USB Wallet in [Lpninja's guide](https://github.com/Scalextrix/SolarCoin-Raspberry-Pi-Node/blob/master/StorageonUSBforROKOS.md)
* Service to autostart daemon in case power down
* Staking! send some SLRs from an exchange and get some interest return.

Thanks to [Scalextrix](https://github.com/Scalextrix/SolarCoin-Raspberry-Pi-Node) and SolarCoin Community for the support!

PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR
OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH USE OR OTHER DEALINGS.
