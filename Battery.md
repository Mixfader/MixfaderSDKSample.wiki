# Battery

## The feature
You can use the following material to retrieve some statistics from MixFader.

## Request a battery level update
```java
    mixFaderInterface.readBatteryLevel();
```

## Retrieve the current battery level value (in percentage)
```java
    final int batteryLevel = mixFaderInterface.getBatteryLevel();
```

## Retrieve the current battery charging state
```java
    final boolean charging = mixFaderInterface.isCharging();
```

## Listen for battery events
```java
    mixFaderInterface.registerBatteryListener(mixfaderBatteryListener);
```

```java
    mixFaderInterface.unregisterBatteryListener(mixfaderBatteryListener);
```

Implementation :
```java
private MixFaderBatteryListener mixfaderBatteryListener = new MixFaderBatteryListener() {
    @Override
    public void onMixFaderBatteryValueUpdated(MixFaderInterface mixFaderInterface, final int batteryValue) {
        // Called when a new battery level value is available
    }

    @Override
    public void onMixFaderBatteryChargingStatusChanged(MixFaderInterface mixFaderInterface, final boolean isCharging) {
        // Called when the charging status changed
    }
};
```