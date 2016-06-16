# Calibration

You can use the following material to manage the calibration of MixFader.

### Start a calibration process with MixFader
* **Android**
```java
    mixFaderInterface.startCalibration();
```
* **iOS**
```objc
   [mixFaderInterface startNewCalibrationWithCompletion:^(BOOL succes, uint16_t cutMin, uint16_t cutMax, uint16_t calMin, uint16_t calMax, NSError * _Nullable error) {

   }];
```

### Cancel a calibration process
* **Android**
```java
    mixFaderInterface.cancelCalibration();
```
* **iOS**
```objc
   [mixFaderInterface cancelCalibration];
```

### Reset the calibration parameters to factory ones
* **Android**
```java
    mixFaderInterface.resetCalibration();
```
* **iOS**
```objc
   [mixFaderInterface resetCalibration];
```
### Get the current calibration state
* **Android**
```java
    final boolean calibrating = mixFaderInterface.isCalibrating();
```
* **iOS**
```objc
   BOOL calibrating = mixFaderInterface.calibrating;
```

### Retrieve the calibration metrics
* **Android**
```java
    final int cutMin = mixFaderInterface.getCutMin();
    final int cutMax = mixFaderInterface.getCutMax();
    final int calibrationMin = mixFaderInterface.getCalibrationMin();
    final int calibrationMax = mixFaderInterface.getCalibrationMax();
```
* **iOS**
```objc
    int cutMin = mixFaderInterface.cutMin;
    int cutMax = mixFaderInterface.cutMax;
    int calibrationMin = mixFaderInterface.calibrationMin;
    int calibrationMax = mixFaderInterface.calibrationMax;
```
***
### Listen for calibration events
You can register / unregister for the calibration event.
The SDK provide you with an useful state parameter to understand the calibration process. 7 states are available:
* `CALIBRATION_IDLE`
* `CALIBRATION_START`
* `CALIBRATION_LEFT_DONE`
* `CALIBRATION_RIGHT_DONE`
* `CALIBRATION_FAIL`
* `CALIBRATION_CANCELLED`
* `CALIBRATION_END`  

The standard calibration process is the following:
`CALIBRATION_START` -> `CALIBRATION_LEFT_DONE` / `CALIBRATION_RIGHT_DONE` -> `CALIBRATION_END`  
`CALIBRATION_END` will be fired when both `CALIBRATION_LEFT_DONE` and `CALIBRATION_RIGHT_DONE` are completed. The order does not matter.

#### Android
Implement `MixFaderCalibrationListener ` :
```java
private MixFaderCalibrationListener mixfaderCalibrationListener = new MixFaderCalibrationListener() {
    @Override
    public void onCalibrationStateChanged(MixFaderInterface mixFaderInterface, final int newState) {
        // Indicates that the calibration state was updated within the calibration process
    }
};
```
And don't forget to register/unregister it !
```java
    //register
    mixFaderInterface.registerCalibrationListener(mixfaderCalibrationListener);
    //unregister
    mixFaderInterface.unregisterCalibrationListener(mixfaderCalibrationListener);
```

#### iOS
Implement `MixFaderCalibrationListener ` :

```objc
@protocol MXFCalibrationObserver <NSObject>
   @optional
   - (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didChangeCalibrationState:(MXFCalibrationStateType)state;
@end
```
And don't forget to register/unregister it !
```objc
   //register
   [mixFaderInterface addCalibrationObserver:mixfaderCalibrationObserver];
   //unregister
   [mixFaderInterface removeCalibrationObserver:mixfaderCalibrationObserver];
```