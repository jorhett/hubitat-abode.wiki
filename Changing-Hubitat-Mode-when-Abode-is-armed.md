One of the most useful features provided this driver is to update the Hubitat Mode to reflect the Abode alarm state.

## Hubitat Modes

This page covers how to adjust the mode based on Abode status. For information on creating and using Hubitat modes, see Hubitat's documentation:
* [Hubitat Modes](https://docs.hubitat.com/index.php?title=Modes) documentation
* [Mode Manager](https://docs.hubitat.com/index.php?title=Mode_Manager) documentation
* [How to Set Modes and Use Hubitat Mode Manager](https://www.youtube.com/watch?v=dQ9oRZxynAs) - Video training

## Update Hubitat mode when Abode is armed Away

Go to the Abode driver and select a Hubitat Mode to be selected when Abode gateway mode changes to Away. This is not enabled by default--you must make a selection to enable this feature.

![](https://github.com/jorhett/hubitat-abode/blob/master/images/preferences.png)

## Update Hubitat mode when Abode is armed Home

The exact same change is possible when Abode gateway mode changes to Home. You must make a selection to enable this feature.

## Return from Away when Abode is disarmed

There is a switch named your device name with **-isArmed** appended. You can make use of that switch for things like Mode Manager's _Return from Away_ functionality.

1. Open the **Mode Manager** app
1. Click on **Set mode with switches**
1. Enable **Use time settings for Return from Away**
1. Select switches(OFF) for Return from Away: select _your-Abode-device_**-isArmed**

It will look like the following:

![](https://github.com/jorhett/hubitat-abode/blob/master/images/mode-manager-return-from-away.png)




