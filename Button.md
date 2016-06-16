# Button

You can use the following material to manage the two states button of Mixfader
> ⚠️ Note : <br\>
Long press on button will disconnect you from the Mixfader, or turn it off. 

### Retrieve the current button state
* **Android**
```java
    final boolean buttonPushed = mixFaderInterface.isButtonPushed();
```
* **iOS**
```objc
   BOOL buttonPushed = mixfaderInterface.buttonPushed;
```
***
## Listen for button events
You can register / unregister for the battery event:

#### Android
Implement `MixFaderButtonListener ` :
```java
private MixFaderButtonListener mixfaderButtonListener = new MixFaderButtonListener() {
    @Override
    public void onMixFaderButtonStateChanged(MixFaderInterface mixFaderInterface, final boolean isPushed) {
        // Called when the mixfader button state changed    
    }
};
```
And don't forget to register/unregister it !
```java
    //register
    mixFaderInterface.registerButtonListener(mixfaderButtonListener);
    //unregister
    mixFaderInterface.unregisterButtonListener(mixfaderButtonListener);
```

#### iOS
Implement `MixFaderButtonListener ` :
```objc
@protocol MXFButtonObserver <NSObject>
   @optional
   - (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didChangeButtonState:(BOOL)buttonPush;
@end
```
And don't forget to register/unregister it !
```java
    //register
    [mixFaderInterface addButtonObserver:mixfaderButtonListener];
    //unregister
    [mixFaderInterface removeButtonObserver:mixfaderButtonListener];
```