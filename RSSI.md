# Rssi

You can use the following material to deal with RSSI (Received Signal Strength Indication).<br>
This gives you how far is MixFader from your device.

### Retrieve the current rss value
* **Android**
```java
    final int rssi = mixFaderInterface.getRssi();
```
* **iOS**
```objc
   NSNumber *rssi = mixFaderInterface.rssi;
```
<br\>
### Retrieve a formatted rssi value as RssiLevel
This formatted value will be one of the following values:
* `RSSI_VERY_LOW`
* `RSSI_LOW`
* `RSSI_NORMAL`
* `RSSI_HIGH`
* `RSSI_VERY_HIGH`  
This can be useful for an UI indicator.  

* **Android**
```java
    final int rssiLevel = mixFaderInterface.getRssiLevel();
```
* **iOS**
```objc
    MXFRSSILevelType rssiLevel = mixFaderInterface.rssiLevel;
```

***
## Listen for rssi events
You can register / unregister for the rssi event. 

#### Android
Implement `MixFaderRssiListener` :
```java
private MixFaderRssiListener mixfaderRssiListener = new MixFaderRssiListener() {
    @Override
    public void onMixFaderRssiUpdated(final MixFaderInterface mixFaderInterface, final int rssi) {
        // Called when the device updated the rssi value of the connection
    }
};
```
And don't forget to register/unregister it !
```java
    // register
    mixFaderInterface.registerRssiListener(mixfaderRssiListener);
    // unregister
    mixFaderInterface.unregisterRssiListener(mixfaderRssiListener);
```

#### iOS
Implement `MXFRSSIObserver` :
```objc
@protocol MXFRSSIObserver <NSObject>
@optional
- (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didUpdateRssi:(nonnull NSNumber*)rssi;

@end
```
And don't forget to register/unregister it !
```objc
    // register
    [mixFaderInterface addRSSIObserver:aMixfaderRssiObserver];
    // unregister
    [mixFaderInterface removeRSSIObserver:aMixfaderRssiObserver];
```