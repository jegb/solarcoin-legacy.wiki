# Install Armbian, flash this image over a uSD card with Etcher.
configure new root password (default root/1234). Skip setting up more users.
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install dialog tasksel

# Setup Lubuntu Desktop.
sudo reboot

Login

Rest over ssh or locally on the terminal.

# Install dependencies
sudo apt-get install libqrencode-dev libqt5webkit5-dev qt5-qmake libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev-tools libminiupnpc-dev libdb4.8++ libdb5.3++-dev git rng-tools -y

