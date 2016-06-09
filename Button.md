# Button

## The feature
You can use the following material to manage the two states button of Mixfader
> ⚠️ Note : <br\>
Long press on button will disconnect you from the Mixfader, or turn it off. 

## Retrieve the current button state
###Android
```java
    final boolean buttonPushed = mixFaderInterface.isButtonPushed();
```
###iOS
```objc
   BOOL buttonPushed = mixfaderInterface.buttonPushed;
```

## Listen for button events
The button module conform to the Listener/Observer architecture of the SDK. You can register / unregister for the button event with the following :

###Android
```java
    //register
    mixFaderInterface.registerButtonListener(mixfaderButtonListener);
    //unregister
    mixFaderInterface.unregisterButtonListener(mixfaderButtonListener);
```
###iOS
```java
    //register
    [mixFaderInterface addButtonObserver:mixfaderButtonListener];
    //unregister
    [mixFaderInterface removeButtonObserver:mixfaderButtonListener];
```

Implementation :
###Android
```java
private MixFaderButtonListener mixfaderButtonListener = new MixFaderButtonListener() {
    @Override
    public void onMixFaderButtonStateChanged(MixFaderInterface mixFaderInterface, final boolean isPushed) {
        // Called when the mixfader button state changed    
    }
};
```
###iOS
```objc
@protocol MXFButtonObserver <NSObject>
   @optional
   - (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didChangeButtonState:(BOOL)buttonPush;
@end
```