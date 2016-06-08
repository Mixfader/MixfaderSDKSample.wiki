# Calibration

## The feature
You can use the following material to manage the calibration of MixFader.

## Start a calibration process with MixFader
```java
    mixFaderInterface.startCalibration();
```

## Cancel a calibration process
```java
    mixFaderInterface.cancelCalibration();
```

## Reset the calibration parameters to factory ones
```java
    mixFaderInterface.resetCalibration();
```

## Get the current calibration state
```java
    final boolean calibrating = mixFaderInterface.isCalibrating();
```

## Retrieve the calibration metrics
```java
    final int cutMin = mixFaderInterface.getCutMin();
    final int cutMax = mixFaderInterface.getCutMax();
    final int calibrationMin = mixFaderInterface.getCalibrationMin();
    final int calibrationMax = mixFaderInterface.getCalibrationMax();
```

## Listen for calibration events
```java
    mixFaderInterface.registerCalibrationListener(mixfaderCalibrationListener);
```

```java
    mixFaderInterface.unregisterCalibrationListener(mixfaderCalibrationListener);
```

Implementation :
```java
private MixFaderCalibrationListener mixfaderCalibrationListener = new MixFaderCalibrationListener() {
    @Override
    public void onCalibrationStateChanged(MixFaderInterface mixFaderInterface, final int newState) {
        // Indicates that the calibration state was updated within the calibration process
    }
};
```