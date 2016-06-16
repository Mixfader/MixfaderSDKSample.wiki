# Crossfader
You can use the following material to manage all what is about the crossfader values coming from MixFader.

### Manage crossfader data notification state
* **Android**
```java
    mixFaderInterface.setCrossfaderNotificationEnable(true);
```
* **iOS**
```objc
[mixfaderInterface faderNotificationEnable:true completion:^(BOOL succes, NSError *error, BOOL state) {
	
	}];
```

Retrieve the current notification state:
* **Android**
```java
    mixFaderInterface.isNotificationEnable()
```
* **iOS**
```objc
   BOOL enable = mixfaderInterface.faderNotificationEnable;
```

### Reverse the crossfader orientation ('Hamster' mode)
* **Android**
```java
    mixFaderInterface.setCrossfaderOrientationReverse(true);
```
* **iOS**
```objc
   [mixfaderInterface reverseFaderOrrientation:true];
```

Retrieve the current orientation state:
* **Android**
```java
    mixFaderInterface.isOrientationReverse()
```
* **iOS**
```objc
   BOOL reverse = mixfaderInterface.faderOrientationReverse;
```
### Manage the notification mode
You can use :
- `NOTIFICATION_ALWAYS` to always receive the crossfader current value
- `NOTIFICATION_ON_VALUE_CHANGED` to receive the crossfader value only when its value changed

* **Android**
```java
    mixFaderInterface.setCrossfaderNotificationMode(MixFaderInterface.NOTIFICATION_ALWAYS);
```
* **iOS**
```objc
   [mixfaderInterface changeFaderNotificationMode:NOTIFICATION_ALWAYS];
```
***
## Listen for crossfader events
You can register / unregister for crossfader events.

#### Android
Implement `MixFaderCrossfaderListener` :
```java
private MixFaderCrossfaderListener mixFaderCrossfaderListener = new MixFaderCrossfaderListener() {
    @Override
    public void onCrossfaderValueChanged(MixFaderInterface mixFaderInterface, final float crossfaderValue) {
        // Called when the application received a crossfader data from the mixfader
    }
};
```
And don't forget to register/unregister it !
```java
    //register
    mixFaderInterface.registerCrossfaderListener(mixFaderCrossfaderListener);
    //unregister
    mixFaderInterface.unregisterCrossfaderListener(mixFaderCrossfaderListener);
```
#### iOS
Implement `MXFFaderObserver` :
```objc
@protocol MXFFaderObserver <NSObject>
@optional
- (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didUpdateFaderValue:(float)faderValue;
@end
```
And don't forget to register/unregister it !
```java
    //register
    [mixFaderInterface addFaderObserver:mixFaderCrossfaderObserver];
    //unregister
    [mixFaderInterface removeFaderObserver:mixFaderCrossfaderObserver];
```
