# Battery

You can use the following material to interact with the battery of MixFader.  
Several actions are available:

### Retrieve the current battery level value (in percentage)
* **Android**

```java
   final int batteryLevel = mixFaderInterface.getBatteryLevel();
```
* **iOS**
```objc
   int batteryLevel = mixFaderInterface.batteryValue;
```

### Request a battery level update
* **Android**
```java
    mixFaderInterface.readBatteryLevel();
```
* **iOS**
```objc
   [mixFaderInterface readBatteryLevelWithCompletion:^(NSInteger battery, BOOL charging, NSError * _Nullable error) {
		
   }];
```

### Retrieve the current battery charging state
* **Android**
```java
    final boolean charging = mixFaderInterface.isCharging();
```
* **iOS**
```objc
   BOOL charging = mixFaderInterface.charging;
```
***
## Listen for battery events
You can register / unregister for several battery events.

#### Android  
Implement `MixFaderBatteryListener` :

```java
private MixFaderBatteryListener mixfaderBatteryListener = new MixFaderBatteryListener() {
    @Override
    public void onMixFaderBatteryValueUpdated(MixFaderInterface mixFaderInterface, final int batteryValue) {
        // Called when a new battery level value is available
    }

    @Override
    public void onMixFaderBatteryChargingStatusChanged(MixFaderInterface mixFaderInterface, final boolean isCharging) {
        // Called when the charging status changed
    }
};
```
And don't forget to register/unregister it !
```java
    // register
    mixFaderInterface.registerBatteryListener(mixfaderBatteryListener);
    // unregister
    mixFaderInterface.unregisterBatteryListener(mixfaderBatteryListener);
```

#### iOS
Implement `MXFBatteryObserver ` :
```objc
@protocol MXFBatteryObserver <NSObject>
   @optional
   - (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didChangeBatteryChargeState:(BOOL)charge;

   - (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didUpdateBatteryLevel:(NSInteger)battery;
@end
```
And don't forget to register it !
```objc
    // register
    [mixFaderInterface addBatteryObserver:mixfaderBatteryListener];
    // unregister
    [mixFaderInterface removeBatteryObserver:mixfaderBatteryListener];
```