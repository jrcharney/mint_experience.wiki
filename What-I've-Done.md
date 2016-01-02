>  The contents of this page are under construction and out of order.

### Install Curl

```
whereis curl 
sudo apt-get install libcurl3
```

### Install f.lux

```
sudo add-apt-repository ppa:kilian/f.lux
sudo apt-get update
sudo apt-get install fluxgui
fluxgui
```

### Install spotify

```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys BBEBDCB318AD50EC6865090613B00F1FD2C19886
echo deb http://repository.spotify.com stable non-free | sudo tee /etc/apt/sources.list.d/spotify.list
sudo apt-get update
sudo apt-get install spotify-client
```


### Install Chrome

```
sudo dpkg -i google-chrome-stable_current_amd64.deb
```

### Install Steam

```
sudo dpkg -i steam_latest.deb
```

### Install Dropbox

```
sudo dpkg -i dropbox_2015.10.28_amd64.deb

```

## Repos to add

deb http://ppa.launchpad.net/scribus/ppa/ubuntu trusty main 
deb-src http://ppa.launchpad.net/scribus/ppa/ubuntu trusty main 


```
sudo add-apt-repository ppa:otto-kesselgulasch/gimp     # Gimp image editor (compare with Adobe Photoshop)
sudo add-apt-repository ppa:inkscape.dev/stable         # Inkscape SVG editor (compare with Adobe Illustrator)
sudo add-apt-repository ppa:scribus/ppa                 # Scribus (compare with Adobe InDesign Publisher)
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install gimp inkscape scribus
```

## Packages to install

```
sudo apt-get install libcurl3 python-gpgme htop wavemon tmux lm-sensors g++ ncurses-dev xsel python-xlib

```

### Install git

```
sudo add-apt-repository ppa:git-core/ppa
sudo apt-get update
sudo apt-get install git
git --version
whereis git
cd ..
git config --global user.name "Your Name"
git config --global user.email "you@email.com"
git config --list
nano ~/.gitconfig       # edit any extra settings. More later.
```

### Install vim

```
cd ~/Software/
git clone https://github.com/vim/vim
cd vim
git pull
cd src
./configure && make && sudo make install
cd ~/Software/
git clone https://github.com/jrcharney/hacktop
cd hacktop/vim
cp .vimrc ~/.vimrc
sudo .vimrc /root/.vimrc