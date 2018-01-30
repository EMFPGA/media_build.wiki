# Gotech MK610 DVB S/S2 PCIe Card User Guide
## Quick Start
This open source Linux driver for MK610 card is based on [ljalves](https://github.com/ljalves/media_build)'s work.   
You can also reference to [this link](https://github.com/tbsdtv/linux_media/wiki).
### Downloading & Installation 
git clone https://github.com/emfpga/media_build.git    
git clone --depth=1 https://github.com/emfpga/linux_media.git -b latest ./media      
cd media_build      
sudo make dir DIR=../media    
sudo make distclean    
sudo make -j4    
sudo make install   
reboot   
### Firmware 
wget  https://github.com/EMFPGA/Firmware/blob/master/dvb-fe-mxl5xx.fw    
sudo cp dvb-fe-mxl5xx.fw /lib/firmware/

