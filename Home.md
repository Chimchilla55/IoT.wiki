Welcome to the IoT wiki!


## Creating the Server


# 1) Installing the Proper Packages:
### Upgrade the Raspberry Pi with the following commands: 
    sudo apt-get install 
    sudo apt-get upgrade
### Install Hostapd: 
    sudo apt-get hostapd
    Hostapd (or host access point daemon) is a package used to setup the configuration of the DHCP (for example: the SSID, Wifi Security, Password, etc). Once you have installed the hostapd package, create a file /etc/hostapd/hostapd.conf and add the following credentials: 
           interface  = wlan0 //wlan0 is the first wireless lan port on the raspberry pi module. Alternatives include 
                        wlan1 (the second wireless port) or eth0 (the only ethernet port on the raspberry pi module). 
           driver          = nl180211 //This is constant; its the where the wifi drivers are located on the raspberry 
                             pi
           ssid           = HED //Customized name for the DHCP 
           hw_mode        = g //Telling the board to use 2.4GHZ frequency 
           channel        = 11 //Specify the channel to use
           wpa            = 1 //Specify the WPA version to use
           wpa_passphrase = ************* //Declare the Passphrase for the DHCP
           wpa_key_mgmt   = WPA -PSK //
           wpa_pairwise   = TKIP CCMP //
           wpa_ptk_rekey  = 600  // 
           macaddr_acl    = 0     //


