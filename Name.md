# Name

You can use the following material to manage the name of MixFader

### Rename MixFader
* **Android**
```java
    mixFaderInterface.rename("My MixFader");
```
* **iOS**
```objc
   [self.interface rename:@"My Mixfader" completion:^(BOOL success, NSError * _Nullable error, NSString * _Nullable name) {
     //check for error 
   }];
```

### Check if a name complies with MixFader constraints

MixFader's name can't be less than 3 chars and more than 17 chars.

* **Android**
```java
    final int error = mixFaderInterface.validateName(name);
    if (error != MixFaderInterface.NAME_VALID) {
        // Display error on UI
    } else {
        mixFaderInterface.rename(name);
    }
```

* **iOS**
```objc
    NSError *error; 
    if(![mixfaderInterface validateName:@"My Mixfader" error:&error])
        // Display error on UI
    } else {
        mixFaderInterface.rename(name);
    }
```

### Retrieve the current MixFader name
* **Android**
```java
    final String name = mixFaderInterface.getName();
```
* **iOS**
```objc
   NSString *name = mixfaderInterface.name;
```
***
## Listen for name events
You can register / unregister for the name event.

#### Android
Implement `MixFaderNameListener` :
```java
private MixFaderNameListener mixfaderNameListener = new MixFaderNameListener() {
    @Override
    public void onMixFaderNameChanged(MixFaderInterface mixFaderInterface, final String name) {
        // Called when the Mixfader name changed
    }
};
```
And don't forget to register/unregister it !
```java
    //register
    mixFaderInterface.registerNameListener(mixfaderNameListener);
    //unregister
    mixFaderInterface.unregisterNameListener(mixfaderNameListener);
```

#### iOS
Implement `MXFRenameObserver` :
```objc
@protocol MXFRenameObserver <NSObject>
@optional
- (void)mixfader:(nonnull MXFMixfaderInterface*)mixfader didChangeName:(nonnull NSString *)name;
@end
```
And don't forget to register/unregister it !
```objc
   // register
    [mixFaderInterface addRenameObserver:aMixfaderRenameObserver];
    // unregister
    [mixFaderInterface removeRenameObserver:aMixfaderRenameObserver];
```