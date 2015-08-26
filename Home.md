# Openwisp
It's Openwisp configuration service's client in WiFi AP. This client software differs from from original openwisp-FW. 

For installing client you need have OpenVPN server and OpenWISP Manager. Client software works on atheros based chips. Configuration format is UCI sintax, so it may work on other wireless chips.
This client software periodical checks configuration md5 hash from manager. For more details check algorithm.
![](https://ktuedu-my.sharepoint.com/personal/vilpalu_ktu_lt/_layouts/15/guestaccess.aspx?guestaccesstoken=Av2d3%2bgLfWglVngrM9RNGsmIC40mcQtY3zo2NlmVMDo%3d&docid=0f03077cd559c4e99b863c2e803d7bd71)

## Fastest way to creat openwisp-fw openwrt image
Firstly, check what openwrt version its supported for your device. I recommend first test openwrt version without openwisp-fw. After you need openwrt image builder (download from openwrt website or compile from openwrt source code).
Next step is in image builder directory add folder files. In this files folder add your custom config (ex. [[openvpn]] certs  ) and openwisp-fw files (all openwisp-fw files must be merged in system folders). After this use following command to create image (this command creates openwrt image for tp-link WDR4300 router):
`make image PROFILE=TLWDR4300 PACKAGES="openwisp-fw snmpd  -wpad-mini" FILES=files/`
After several seconds you have openwrt image.


