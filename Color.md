# Color

## The feature
You can use the following material to manage the color of MixFader

## Set MixFader color
###Android
```java
    mixFaderInterface.setColor(color);
```
###iOS
```objc
   [mixfaderInterface updateColor:theNewColor completion:^(NSError * _Nullable error) {

   }];
```

## Retrieve the current MixFader color
###Android
```java
    final int color = mixFaderInterface.getColor();
```
###iOS
```objc
   NSColor *color = mixfaderInterface.color;
```

## Listen for color events
The rssi module conform to the Listener/Observer architecture of the SDK. You can register / unregister for the rssi event with the following :

###Android
```java
    //register
    mixFaderInterface.registerColorListener(mixfaderColorListener);
    //unregister
    mixFaderInterface.unregisterColorListener(mixfaderColorListener);
```
###iOS
```objc
   //register
   [mixfaderInterface addColorObserver:mixfaderColorObserver];
   //unregister
   [mixfaderInterface removeColorObserver:mixfaderColorObserver];
```

Implementation :
###Android
```java
private MixFaderColorListener mixfaderColorListener = new MixFaderColorListener() {
    @Override
    public void onMixFaderColorChanged(MixFaderInterface mixFaderInterface, final int color) {
        // Indicates that the MixFader color has changed
    }
};
```
###iOS
```objc
@protocol  MXFColorObserver <NSObject>
   @optional
   - (void)mixfader:(nonnull MXFMixfaderInterface*)mixfader didChangeColor:(nonnull COLOR_CLASS *)color;

@end
```