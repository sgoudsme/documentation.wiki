

### Manualy updating an integration
To manually update an integration, an update script is created. This guide will show how it works with the home-assistant integration.
Steps to update the software:
* SSH into the pi. (see [SSH/SCP](Access-ssh-scp))
* Check if there is any update available with: `/opt/yio/scripts/update.sh -r`

>     +                              +          +             +
>     |  Component                   |  GitHub  |  Installed  |
>     +                              +          +             +
>     |  remote-software             |  v0.7.0  |  0.7.0      |
>     |  web-configurator            |  v0.2.1  |  v0.2.1     |
>     |  remote-os                   |  v1.0.1  |  1.0.1      |
>     |  integration.dock            |  v0.6.3  |  0.6.3      |
>     |  integration.homey           |  v0.5.3  |  0.5.3      |
>     |  integration.home-assistant  |  v0.5.5  |  0.5.4      |
>     |  integration.openhab         |  v0.5.3  |  -          |
>     |  integration.spotify         |  v0.5.3  |  0.5.3      |
>     |  integration.bangolufsen     |  v0.2.4  |  0.2.4      |
>     |  integration.roon            |  v0.4.3  |  -          |
>     |  integration.openweather     |  v0.5.3  |  -          |
>     +

* If a new version is available, download the new version of the remote software with:
 `/opt/yio/scripts/update.sh -d integration.home-assistant`. This will download the file to `/tmp/YIO-integration.home-assistant-v0.5.5-RPI0-release.tar` for example.
* Update the app with the following command:
`/opt/yio/scripts/update.sh plugin /tmp/YIO-integration.home-assistant-v0.5.5-RPI0-release.tar`.
Make sure to replace the /tmp/YIO-integration-xxx part with the file that was downloaded.
* Check again if there are any updates. You should see now that it is updated:

>     +                              +          +             +
>     |  Component                   |  GitHub  |  Installed  |
>     +                              +          +             +
>     |  remote-software             |  v0.7.0  |  0.7.0      |
>     |  web-configurator            |  v0.2.1  |  v0.2.1     |
>     |  remote-os                   |  v1.0.1  |  1.0.1      |
>     |  integration.dock            |  v0.6.3  |  0.6.3      |
>     |  integration.homey           |  v0.5.3  |  0.5.3      |
>     |  integration.home-assistant  |  v0.5.5  |  0.5.5      |
>     |  integration.openhab         |  v0.5.3  |  -          |
>     |  integration.spotify         |  v0.5.3  |  0.5.3      |
>     |  integration.bangolufsen     |  v0.2.4  |  0.2.4      |
>     |  integration.roon            |  v0.4.3  |  -          |
>     |  integration.openweather     |  v0.5.3  |  -          |
>     +
