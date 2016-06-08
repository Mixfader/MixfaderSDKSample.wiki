# Statistics

## The feature
You can use the following material to retrieve some statistics from MixFader.

## Request a statistics update
```java
    mixFaderInterface.readStatistics();
```

## Retrieve the current statistics values
```java
    final int crossfaderCyclesCount = mixFaderInterface.getCrossfaderCyclesCount();
    final int batteryCyclesCount = mixFaderInterface.getBatteryCyclesCount();
    final int buttonClicksCount = mixFaderInterface.getButtonClicksCount();
    final int connectionCount = mixFaderInterface.getConnectionCount();
```

## Listen for statistics events
```java
    mixFaderInterface.registerStatsListener(mixfaderStatsListener);
```

```java
     mixFaderInterface.unregisterStatsListener(mixfaderStatsListener);
```

Implementation :
```java
private MixFaderStatsListener mixfaderStatsListener = new MixFaderStatsListener() {
    @Override
    public void onMixFaderStatsChanged(MixFaderInterface mixFaderInterface, final int crossfaderCyclesCount, final int batteryCyclesCount, final int buttonClicksCount, final int connectionsCount) {
        // Indicates that the MixFader internal statistics have been updated
    }
};
```