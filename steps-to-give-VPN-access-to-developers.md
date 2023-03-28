## First create VPN gateway in Azure portal 
* Go to vpn gateway in azure portal.
* Go to Point-to-site configuration and Download VPN Client.
* extract the Vpn client zip file.
* Open the VPN file  and then open azureVPN folder.
* Now open file with name azurevpnconfig.xml file and copy Server address from line 22.

## Import certificate 
* Mean while download certificate and extract it. 
* Open it by using "123pwd" password.
* For MacOS open keychain access > systems > file > import 
* For windows open certificate manager > personal users > certificate and right click and import

## setting VPN client in Mac
* Go to Mac system-setting go to VPN and select add VPN configuration.
* select IKEv2 and paste previously copied server address from azurevpnconfig.xml file in server address and RemoteID.
* Then go to Authenticate and in type select certificate.
* Select certificate with name "P2SChildCert" and paste certificate name in Local Id and create.
* Then go to VPN in setting and connect to VPN gateway.
