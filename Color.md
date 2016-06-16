# Color

You can use the following material to manage the color of MixFader

### Set MixFader color
* **Android**
```java
    mixFaderInterface.setColor(color);
```
* **iOS**
```objc
   [mixfaderInterface updateColor:theNewColor completion:^(NSError * _Nullable error) {

   }];
```

### Retrieve the current MixFader color
* **Android**
```java
    final int color = mixFaderInterface.getColor();
```
* **iOS**
```objc
   NSColor *color = mixfaderInterface.color;
```
***
## Listen for color events
You can register / unregister for the color event.

#### Android
Implement `MixFaderColorListener ` :
```java
private MixFaderColorListener mixfaderColorListener = new MixFaderColorListener() {
    @Override
    public void onMixFaderColorChanged(MixFaderInterface mixFaderInterface, final int color) {
        // Indicates that the MixFader color has changed
    }
};
```
And don't forget to register/unregister it !
```java
    //register
    mixFaderInterface.registerColorListener(mixfaderColorListener);
    //unregister
    mixFaderInterface.unregisterColorListener(mixfaderColorListener);
```

#### iOS
Implement `MXFColorObserver` :
```objc
@protocol  MXFColorObserver <NSObject>
   @optional
   - (void)mixfader:(nonnull MXFMixfaderInterface*)mixfader didChangeColor:(nonnull COLOR_CLASS *)color;

@end
```
And don't forget to register/unregister it !
```objc
   //register
   [mixfaderInterface addColorObserver:mixfaderColorObserver];
   //unregister
   [mixfaderInterface removeColorObserver:mixfaderColorObserver];
```