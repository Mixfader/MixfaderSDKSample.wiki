# Battery

## The feature
You can use the following material to retrieve some statistics from MixFader.

## Request a battery level update
###Android
```java
    mixFaderInterface.readBatteryLevel();
```
###iOS
```objc
   [mixFaderInterface readBatteryLevelWithCompletion:^(NSInteger battery, BOOL charging, NSError * _Nullable error) {
		
   }];
```

## Retrieve the current battery level value (in percentage)
###Android
```java
    final int batteryLevel = mixFaderInterface.getBatteryLevel();
```
###iOS
```objc
   int batteryLevel = mixFaderInterface.batteryValue;
```

## Retrieve the current battery charging state
###Android
```java
    final boolean charging = mixFaderInterface.isCharging();
```
###iOS
```objc
   BOOL charging = mixFaderInterface.charging;
```

## Listen for battery events
The battery module conform to the Listener/Observer architecture of the SDK. You can register / unregister for the battery event with the following :

###Android
```java
    //register
    mixFaderInterface.registerBatteryListener(mixfaderBatteryListener);
    //unregister
    mixFaderInterface.unregisterBatteryListener(mixfaderBatteryListener);
```
###Android
```java
    //register
    [mixFaderInterface addBatteryObserver:mixfaderBatteryListener];
    //unregister
    [mixFaderInterface removeBatteryObserver:mixfaderBatteryListener];
```

Implementation :
###Android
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
###iOS
```objc
@protocol MXFBatteryObserver <NSObject>
   @optional
   - (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didChangeBatteryChargeState:(BOOL)charge;

   - (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didUpdateBatteryLevel:(NSInteger)battery;
@end
```