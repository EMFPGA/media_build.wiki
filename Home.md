# HM610 DVB S/S2 PCIe Card User Guide     
## 0. Features     
▶ integrated with 4 tuners and 8 demods for simultaneously receiving signal from 8 transponders   
▶ support of up to 10 HM610 PCIe cards in one mainboard   
▶ PCIe 2.0 X 1 lane   
▶ open source linux driver   
   
## 1. Quick Start
The Linux driver for HM610 card is based on [ljalves](https://github.com/ljalves/media_build)'s work   
You can also reference to [this link](https://github.com/tbsdtv/linux_media/wiki)    
For any feedback please contact 380572278@qq.com
### Downloading & Installation 
git clone https://github.com/emfpga/media_build.git    
git clone --depth=1 https://github.com/emfpga/linux_media.git -b latest ./media      
cd media_build      
sudo make dir DIR=../media    
sudo make distclean    
sudo make -j4    
sudo make install   
   
### Firmware 
wget  https://github.com/EMFPGA/Firmware/blob/master/dvb-fe-mxl5xx.fw    
sudo cp dvb-fe-mxl5xx.fw /lib/firmware/

reboot

## 2. How to Use MuMuDVB & VLC 
### Installation   
###info: the following procdure was verifiered with UBUNTU 14.04 and later      
apt-get install git subversion make gcc libtool gettext dvb-apps   
git clone https://code.videolan.org/videolan/libdvbcsa.git     
sudo apt-get install dh-autoreconf     
cd libdvbcsa    
./bootstrap    
sudo ./configure --prefix=/usr    
sudo make    
sudo make install     
  
git clone git://github.com/braice/MuMuDVB.git    
cd MuMuDVB   
autoreconf -i -f    
./configure --prefix=/usr --enable-cam-support --enable-scam-support     
make    
make install    
    
sudo apt-get install vlc
## 3. Hardware Setup









