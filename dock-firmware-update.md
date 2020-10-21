
### Manualy OTA updating firmware
Compile or download a new firmware image.
Use Curl to push the firmware

    curl -F "file=@firmware.bin" http://<Dock IP>/update


Replace <Dock IP > with the ip address or hostname of your YIO dock. You will see the dock LED blink during the update process.

It might happen that the dock forgets the wifi credentials. In this case you need to send them over via Bluetooth. The WiFi access point was removed due to stability issues.

Connect to the dock via Bluetooth and send the following json via the Bluetooth serial interface:
`{"ssid":"your_ssid", "password":"your_wifi_password"}`

After this the dock should connect to your network again.
