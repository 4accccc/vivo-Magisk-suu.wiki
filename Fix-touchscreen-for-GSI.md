# Credit  
This solution was provided by [1q23lyc45](https://github.com/1q23lyc45) in [issue #17](https://github.com/4accccc/vivo-Magisk-suu/issues/17).

# Tutorial  
It works on GSI, but not on sGSI. You should use Kitsune Mask or Magisk Alpha(both su and suu are ok, TJW's Magisk is not tested yet)

[Empty module.zip](https://github.com/user-attachments/files/16777559/default.zip)

Extract /oem/vendor.prop from your official ROM before you flash GSI, and copy the content into the 'Empty module's system.prop. Then delete the two rows beginning with 'internet.name' and 'market.name'. Save the file, and then edit module.prop.
```
id=<num+abc+underline>
name=<the module name which will be shown in Magisk Manager, fill it in casually>
version=1.0
versionCode=1
author=<anything you like>
description=<anything you like>
```
After you flash gsi, connect your phone to the computer. Use [scrcpy](https://github.com/Genymobile/scrcpy) to go through the activation progress, install Magisk app, and flash the module you have modified. Then reboot, and the touchscreen should function normally.