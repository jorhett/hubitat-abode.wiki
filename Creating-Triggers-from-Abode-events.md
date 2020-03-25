You can act on changes observed from Abode by using the following setup:

# Rule Machine

## Triggering from an Abode change

1. For Trigger, select **Custom Attribute**
1. Select device: _your Abode device_

You can then create any comparison you like. For example:

![](https://github.com/jorhett/hubitat-abode/blob/master/images/rule-machine-abode-gatewaymode.png)

# Triggers from Events

If you enable forwarding of Abode events to Hubitat as shown below...

![](https://github.com/jorhett/hubitat-abode/blob/master/images/preferences.png)

..then you can create Rules that trigger based on any of the forwarded events. Some examples are shown below:

![](https://github.com/jorhett/hubitat-abode/blob/master/images/events.png)

# Mode Manager

## Return from Away when Abode is disarmed

There is a switch named your device name with **-isArmed** appended. You can make use of that switch for things like Mode Manager's _Return from Away_ functionality.

1. Open the **Mode Manager** app
1. Click on **Set mode with switches**
1. Enable **Use time settings for Return from Away**
1. Select switches(OFF) for Return from Away: select _your-Abode-device_**-isArmed**

It will look like the following:

![](https://github.com/jorhett/hubitat-abode/blob/master/images/mode-manager-return-from-away.png)
