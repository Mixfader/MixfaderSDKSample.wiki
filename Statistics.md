# Statistics

## The feature
You can use the following material to retrieve some statistics from MixFader:
* Crossfader cycle count : the number of cycle of the crossfader
* Battery cycle count : the number of recharge cycle of the battery
* Button push count
* Connection count
<br\>

## Request a statistics update
The statistics module of the SDK allow you to request an update of the statistics values. The call to the `readStatistics` function will trigger the `onMixFaderStatsChanged` callback.

###Android
```java
    mixFaderInterface.readStatistics();
```
###iOS
```objc
    [mixfaderInterface readStatistics:^(BOOL success, NSError * _Nullable error, NSInteger crossfaderCycles, NSInteger batterieCycles, NSInteger buttonClicks, NSInteger connectionCount) {

	}];
```
<br\>
## Retrieve the current statistics values
###Android
```java
    final int crossfaderCyclesCount = mixFaderInterface.getCrossfaderCyclesCount();
    final int batteryCyclesCount = mixFaderInterface.getBatteryCyclesCount();
    final int buttonClicksCount = mixFaderInterface.getButtonClicksCount();
    final int connectionCount = mixFaderInterface.getConnectionCount();
```
###iOS
```objc
    NSInteger crossfaderCyclesCount = mixFaderInterface.crossfaderCycles;
    NSInteger batteryCyclesCount = mixFaderInterface.batteryCycles;
    NSInteger buttonClicksCount = mixFaderInterface.buttonClicks;
    NSInteger connectionCount = mixFaderInterface.connectionCount;
```
<br\>
## Listen for statistics events (Android only)
The statistics module conform to the Listener/Observer architecture of the SDK. You can register / unregister for the Stats event with the following : 
```java
    // register
    mixFaderInterface.registerStatsListener(mixfaderStatsListener);
    // unregister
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