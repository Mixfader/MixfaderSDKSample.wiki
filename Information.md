# Information

## The feature
You can use the following material to retrieve some general data from MixFader.

## Retrieve the current statistics values
###Android
```java
    final String serialNumber = mixFaderInterface.getSerialNumber();
    final int hardwareVersion = mixFaderInterface.getHardwareVersion();
    final int softwareVersion = mixFaderInterface.getSoftwareVersion();
```
###iOS
```objc
    NSString serialNumber = mixFaderInterface.serialNumber();
    NSString hardwareVersion = mixFaderInterface.hardwareVersion();
    NSString softwareVersion = mixFaderInterface.softwareVersion();
```