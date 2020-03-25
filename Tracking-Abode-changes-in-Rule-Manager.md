You can act on changes observed from Abode by using the following setup:

# Automation

## Triggering from an Abode change

1. For Trigger, select **Capability Custom Attribute**
1. Select device: *your device name*

You can then create any comparison you like. For example:

![](https://github.com/jorhett/hubitat-abode/blob/master/images/rule-machine-abode-gatewaymode.png)

## Triggering based on whether Abode is armed

There is a switch named your device name with **-isArmed** appended. You can make use of that switch for things like Mode Manager's *return from Away* functionality.

1. Open the **Mode Manager** app
1. Click on **Set mode with switches**
1. Enable **Use time settings for Return from Away**
1. Select switches(OFF) for Return from Away: select _your-Abode-device_**-isArmed**

It will look like the following:

![](https://github.com/jorhett/hubitat-abode/blob/master/images/mode-manager-return-from-away.png)
