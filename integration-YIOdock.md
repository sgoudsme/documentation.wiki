YIO Dock integration is available by default and makes sure, the Remote and the Dock can communicate. This integration is also responsible for the Infrared signal handling.~~
There is no need to configure anything from user side.

## Send IR codes with the dock (EXPERIMENTAL)
**Please be warned that this is a bit complicated at the moment as it is NOT finished. Only proceed if you know what you are doing and not just blindly follow the instructions.**

**First you need to update the dock firmware:**
Download the firmware from: [https://github.com/YIO-Remote/dock-software/releases/download/v0.1.0/YIO-dock-software-v0.1.0.zip 13](https://github.com/YIO-Remote/dock-software/releases/download/v0.1.0/YIO-dock-software-v0.1.0.zip)

Update the dock firmware as described here: [Update Dock firmware](dock-firmware-update)

**Get the IR codes from the dock:**
To put the dock into IR learning mode and get the IR codes, you need to connect to the dock’s websocket API. (I use the [Simple WebSocket Client for Chrome 9](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwilgcSfsYvqAhXhoosKHZE3B9kQFjAAegQIAhAB&url=https%3A%2F%2Fchrome.google.com%2Fwebstore%2Fdetail%2Fsimple-websocket-client%2Fpfdhoblngboilpfeibdedpjgfnlcodoo%3Fhl%3Den&usg=AOvVaw2xWCPfoynj7BFbDFntk8Fz))

You’ll be asked to authenticate. Send the following json:
`{"type":"auth", "token":"0"}`

To turn on IR learning, send the following json:
`{"type":"dock", "command":"ir_receive_on"}`

After this, aim your IR remote towards the top of the dock and you should see something like this when you press a button:
`{"type":"dock","command":"ir_receive","code":"3;0x20DF40BF;32;0"}`

Note down the code, and of course what button it relates to.
When you’re done, make sure to turn off IR learning by sending the following json:
`{"type":"dock", "command":"ir_receive_off"}`

It’s a good idea to check if the code was recorded correctly. To send an IR code to the dock use the following json and replace the code with the code you got before:
`{"type":"dock","command":"ir_send","code":"3;0x20DF40BF;32;0", "format":"hex"}`

Now that you have verified everything, you need to add these codes to the `config.json` file on your remote.

Add a remote entity:

```
"remote": [
    {
        "commands": [
            {
                "button_map": "POWER_TOGGLE",
                "code": "3;0x20DF40BF;32;0",
                "format": "hex"
            },
            {
                "button_map": "CHANNEL_UP",
                "code": "3;0x20DF40BF;32;0",
                "format": "hex"
            }
        ],
        "entity_id": "remote.living_room",
        "friendly_name": "Living room TV",
        "integration": "YIO-Dock-3C71BFE33DEC",
        "settings": {
            "channel_switching": [
                "DIGIT_SEPARATOR",
                "CHANNEL_NUMBER",
                "CHANNEL_END"
            ],
            "delay": 100
        },
        "supported_features": [
            "POWER_TOGGLE",
            "CHANNEL_UP",
            "CHANNEL_DOWN",
            "VOLUME_UP",
            "VOLUME_DOWN",
            "CURSOR_UP",
            "CURSOR_DOWN",
            "CURSOR_LEFT",
            "CURSOR_RIGHT",
            "CURSOR_OK",
            "MUTE_TOGGLE",
            "DIGIT_0",
            "DIGIT_1",
            "DIGIT_2",
            "DIGIT_3",
            "DIGIT_4",
            "DIGIT_5",
            "DIGIT_6",
            "DIGIT_7",
            "DIGIT_8",
            "DIGIT_9",
            "BACK",
            "MENU",
            "SOURCE",
            "GUIDE",
            "INFO",
            "APP"
        ]
    }
]

```

Make sure to add all the supported features you need, the UI will change based on these. You can check what’s supported here: [https://github.com/YIO-Remote/integrations.library/blob/master/src/yio-interface/entities/remoteinterface.h 12](https://github.com/YIO-Remote/integrations.library/blob/master/src/yio-interface/entities/remoteinterface.h)

To add the IR codes, you need to map the commands to buttons. The `button_map` key defines the command you can see in the interface header file. Here you add the code and the format. Format is always `hex`.

It’s very important to match the `integration` key to the unique integration id of your dock integration. So the remote will know where to send the codes.

