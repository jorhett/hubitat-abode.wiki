There are two ways you can arm or disarm Abode from Hubitat. As Hubitat is focused on automation, let's show how that works first.

# Automation

You can make the rule based on any criteria you like, but for this example we'll use Hubitat's modes. As shown in this rule, any time the mode becomes *Away* it will arm Abode for away. If the mode becomes night, it will arm Abode for Home.

![](https://github.com/jorhett/hubitat-abode/blob/master/images/rule-machine-arm-abode.png)

## Selecting an Abode action

The process to select an action provided by the Abode device isn't super obvious. You have to perform the following steps:

1. Select **Set Mode or Variables, Run Custom Action**
1. Select **Run Custom Action**
1. Select capability of action device: **Actuator**
1. Select Actuators to act on: *your device name*
1. Select custom command: *the action you want*

When you are done it should look like this:

![](https://github.com/jorhett/hubitat-abode/blob/master/images/rule-machine-action-abode-actuator.png)

# Direct manipulation

If you need immediate direct manipulation you can use the functions on the driver page:

![](https://github.com/jorhett/hubitat-abode/blob/master/images/controls.png)

