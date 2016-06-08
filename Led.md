# Led

## The feature
You can use the following material to manage the led of MixFader

## Make the led blink
###Android
```java
    mixFaderInterface.blinkLed();
```

###iOS
```objc
   [mixFaderInterface blinkLedWithCompletion:^(NSError * _Nullable error) {
		
   }];
```