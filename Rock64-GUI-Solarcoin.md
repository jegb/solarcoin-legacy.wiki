# Install Armbian, flash this image over a uSD card with Etcher.
configure new root password (default root/1234). Skip setting up more users.
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install dialog tasksel

# Setup Lubuntu Desktop.
sudo reboot

Login

Next over ssh or locally on the terminal complete installation steps. If you login via ssh, remember the user is root and the new password is the one you set in first place.

ssh root@your_rock64_ipaddress

# Install dependencies
sudo apt-get install libqrencode-dev libqt5webkit5-dev qt5-qmake libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev-tools libminiupnpc-dev libdb4.8++ libdb5.3++-dev git rng-tools -y libleveldb1v5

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

Edit the line that reads 'array<int, THREAD_MAX> vnThreadsRunning;' *TIP; you can search for the line with CRTL+W make the line so it reads

boost::array<int, THREAD_MAX> vnThreadsRunning;

CTRL+X, Y and ENTER to save the changes

cd solarcoin-legacy

qmake -qt=qt5

make

NOTE: ** This is going to take a long time, go and prepare an espresso or two **

sudo install -m 755 solarcoin-qt /usr/local/bin/solarcoin-qt

You are done with the terminal window, and can close it, if you are on SSH you now need to start the desktop environment.



