# Rssi

## The feature
You can use the following material to deal with RSSI (Received Signal Strength Indication).<br>
This gives you how far is MixFader from your device.

## Retrieve the current rssi value
```java
    final int rssi = mixFaderInterface.getRssi();
```

## Retrieve a formatted rssi value as RssiLevel
```java
    final int rssiLevel = mixFaderInterface.getRssiLevel();
```

This formatted value will be one of the following values:
- `RSSI_VERY_LOW`
- `RSSI_LOW`
- `RSSI_NORMAL`
- `RSSI_HIGH`
- `RSSI_VERY_HIGH`
<br>This can be useful for an UI indicator.

## Listen for rssi events
```java
    mixFaderInterface.registerRssiListener(mixfaderRssiListener);
```

```java
    mixFaderInterface.unregisterRssiListener(mixfaderRssiListener);
```

Implementation :
```java
private MixFaderRssiListener mixfaderRssiListener = new MixFaderRssiListener() {
    @Override
    public void onMixFaderRssiUpdated(final MixFaderInterface mixFaderInterface, final int rssi) {
        // Called when the device updated the rssi value of the connection
    }
};
```