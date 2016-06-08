# Crossfader
## The feature
You can use the following material to manage all what is about the crossfader values coming from MixFader.

## Enable crossfader data notifications

###Android
```java
    mixFaderInterface.setCrossfaderNotificationEnable(true);
```
###iOS
```objc
[mixfaderInterface faderNotificationEnable:true completion:^(BOOL succes, NSError *error, BOOL state) {
	
	}];
```

The current state is given by :
###Android
```java
    mixFaderInterface.isNotificationEnable()
```
###iOS
```objc
   BOOL enable = mixfaderInterface.faderNotificationEnable;
```

## Reverse the crossfader orientation ('Hamster' mode)
###Android
```java
    mixFaderInterface.setCrossfaderOrientationReverse(true);
```
###iOS
```objc
   [mixfaderInterface reverseFaderOrrientation:true];
```

The current state is given by :
###Android
```java
    mixFaderInterface.isOrientationReverse()
```
###iOS
```objc
   BOOL reverse = mixfaderInterface.faderOrientationReverse;
```
## Manage the notification mode
You can use :
- `NOTIFICATION_ALWAYS` to always receive the crossfader current value
- `NOTIFICATION_ON_VALUE_CHANGED` to receive the crossfader value only when its value changed

###Android
```java
    mixFaderInterface.setCrossfaderNotificationMode(MixFaderInterface.NOTIFICATION_ALWAYS);
```
###iOS
```objc
   [mixfaderInterface changeFaderNotificationMode:NOTIFICATION_ALWAYS];
```

## Listen for crossfader events
The crossfader module conform to the Listener/Observer architecture of the SDK. You can register / unregister for any crossfader event with the following :
###Android
```java
    //register
    mixFaderInterface.registerCrossfaderListener(mixFaderCrossfaderListener);
    //unregister
    mixFaderInterface.unregisterCrossfaderListener(mixFaderCrossfaderListener);
```
###iOS
```java
    //register
    [mixFaderInterface addFaderObserver:mixFaderCrossfaderObserver];
    //unregister
    [mixFaderInterface removeFaderObserver:mixFaderCrossfaderObserver];
```

Implementation :
###Android
```java
private MixFaderCrossfaderListener mixFaderCrossfaderListener = new MixFaderCrossfaderListener() {
    @Override
    public void onCrossfaderValueChanged(MixFaderInterface mixFaderInterface, final float crossfaderValue) {
        // Called when the application received a crossfader data from the mixfader
    }
};
```
###iOS
```objc
@protocol MXFFaderObserver <NSObject>
@optional
- (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didUpdateFaderValue:(float)faderValue;
@end
```
