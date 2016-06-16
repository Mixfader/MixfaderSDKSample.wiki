# Led

You can use the following material to make your MixFader led blink.

### Make the led blink
* **Android**
```java
    mixFaderInterface.blinkLed();
```

* **iOS**
```objc
   [mixFaderInterface blinkLedWithCompletion:^(NSError * _Nullable error) {
		
   }];
```