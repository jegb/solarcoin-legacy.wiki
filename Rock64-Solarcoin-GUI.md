# Install Armbian on Rock64

Download, expand, and Flash the img contained in [this zip file](https://dl.armbian.com/rock64/Ubuntu_xenial_default_nightly.7z) over a uSD card with Etcher. 
I had tried several images, and this one was the result of many tests. If you decide to use something different than this (Armbian_5.34.171121_Rock64_Ubuntu_xenial_default_4.4.77.img) and it works, I would like to hear !

Over ssh or locally on the terminal complete installation steps. 

    ssh root@your_rock64_ipaddress

if you don't know which is your rock64 ip address try this from another computer:

    nmap -sn 192.168.1.* 

which will enumerate the hosts in your local network (presuming your network subdomain is xxx.xxx.1.xxx).

    Starting Nmap 7.60 ( https://nmap.org ) at 2018-03-07 20:02 CET
    Nmap scan report for router.asus.com (192.168.1.1)
    Host is up (0.0026s latency).
    Nmap scan report for rock64 (192.168.1.155)
    Host is up (0.011s latency).

Lets rock !

![](https://github.com/jegb/solarcoin-legacy/blob/master/lets_rock.png)

Replace default password root/1234 password for something less obvious. Skip setting up more users. If you are logged as root, you can omit sudo (#), if you created additional users (rock64 for example):

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install dialog tasksel

# Setup Lubuntu Desktop

    tasksel

Scroll down the list and select "Lubuntu Desktop".

![](https://github.com/jegb/solarcoin-legacy/blob/master/lubuntu_tasksel.png)

    sudo reboot

Login as root or rock64

# Install dependencies

    sudo apt-get install libqrencode-dev libqt5webkit5-dev qt5-qmake qtbase5-dev libqt5gui5 libquazip5-dev libquazip5-1 libqt5core5a libqt5dbus5 qttools5-dev-tools libminiupnpc-dev libdb4.8++ libdb5.3++-dev git rng-tools -y libleveldb1v5

    sudo nano /etc/default/rng-tools

In the file uncomment (remove the # symbol) from this line

    HRNGDEVICE=/dev/hwrng

CTRL+X, Enter & Y to save

    sudo reboot

** If you are on SSH you will lose connection, log back in to continue **

# Install Solarcoin
Clone the SolarCoin Github, compile and install the client / node with following commands:

    git clone https://github.com/onsightit/solarcoin-legacy.git

    nano solarcoin-legacy/src/net.cpp

Search with Ctrl+W the line that contains,

    array<int, THREAD_MAX> vnThreadsRunning;

and replace it for :

     boost::array<int, THREAD_MAX> vnThreadsRunning;

CTRL+X, Y and ENTER to save the changes

Now, fixing the libleveldb dependency:

Getting lib leveldb, 

    git clone https://github.com/google/leveldb.git
    cd leveldb
    make
    scp out-static/lib* out-shared/lib* /usr/local/lib/
    cd include/
    scp -r leveldb /usr/local/include/
    ldconfig

Fix dependency from local to system :

    cd /root/solarcoin-legacy/
    nano src/makefile.unix

and fix this section in line 146 (you can pick this file from this repo):

    LIBS += $(CURDIR)/leveldb/libleveldb.a $(CURDIR)/leveldb/libmemenv.a
    DEFS += $(addprefix -I,$(CURDIR)/leveldb/include)
    DEFS += $(addprefix -I,$(CURDIR)/leveldb/helpers)

replacing for:
    
    LIB_LEVELDB_DIR=/usr/local/lib
    LIBS += $(LIB_LEVELDB_DIR)/libleveldb.a $(LIB_LEVELDB_DIR)/libmemenv.a
    DEFS += $(addprefix -I,$(LIB_LEVELDB_DIR)/include)
    DEFS += $(addprefix -I,$(LIB_LEVELDB_DIR)/helpers)

CTRL+X, Y and ENTER to save the changes

    qmake -qt=qt5

ignore few warnings ...

    nano Makefile

Patch this file adding these references to leveldb new location, replace the the references in both lines (note I just clipped the line shorter, leave the rest same):

    INCPATH       = -Isrc -Isrc/json -Isrc/qt -I/usr/local/lib/include -I/usr/local/helpers 
and below

    LIBS          = $(SUBLIBS) -lqrencode -lminiupnpc /usr/local/lib/libleveldb.a /usr/local/lib/libmemenv.a
    
CTRL+X, Y and ENTER to save the changes

    make

NOTE: building this currently is blocked by [this bug](https://bugreports.qt.io/browse/QTBUG-65103?attachmentSortBy=dateTime).

Once sorting the workaround, will continue from here.......

    sudo install -m 755 solarcoin-qt /usr/local/bin/solarcoin-qt

You are done with the terminal window, and can close it, if you are on SSH you now need to start the desktop environment.

    sudo service lightdm start

# Launch Qt SolarCoin app, run command:

    solarcoin-qt



