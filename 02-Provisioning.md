# D.  Thermostat Provisioning

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text, tables, and diagram text (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)



## 1.  Browser based provisioning instructions

- The thermostat must be powered with 24VAC at terminals RC & R
- Set thermostat (8820) to Provisioning Mode:

Press MENU


Press SETUP


Press NEXT 4 times to select WIFI DISCONNECT AND CLEAR SETTINGS


Press UP to select YES


Press DONE

- The thermostat will broadcast an SSID which includes the model number and last six characters of the MAC ID. Example: APRILAIRE8820A50107
- Connect to this SSID with your device/PC.
- Open a browser and go to 192.168.1.99/index.html (see image below for example)
- The thermostat will display available networks.  Select the network SSID you want the thermostat to connect to.
- On the following screen, enter the network password.  If you need to setup a static IP address, Click the Advanced Option box. If not using static, you will have to determine the IP of the thermostat through some other means (like your router UI or a network scanning Android app) .
- Click Save and Apply.  The thermostat will now attempt to connect to your network.
- Now you should now be able to connect to the thermostat server at the IP Address assigned in previous steps.  The port number is 8000.
