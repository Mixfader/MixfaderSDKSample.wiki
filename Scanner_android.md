# Scan for nearby MixFaders on Android devices

The Scanning API is pretty straighforward. You can retrieve the `MixFaderScanner` and use it according to your needs.<br><br>
You first need to initialize the MixFaderScanner and check the result code :
```java
    MixFaderScanner mixfaderScanner = MixFaderScanner.getInstance();
    final MixFaderScanner.InitResult initResult = mixfaderScanner.init(getApplicationContext());
```

If the `mixfaderScanner.init(context)` call does not return `InitResult.SUCCESS`, you need to fix your current configuration according to the error code.
This ensures you have all the permissions and features needed for MixFader to work properly.

- `SUCCESS` : The initialization is successful !
- `ERROR_NULL_CONTEXT` : The given context was `null`. This is not allowed.
- `ERROR_BLE_NOT_SUPPORTED` : Sadly, Bluetooth Low Energy is not supported on the device.
- `ERROR_INVALID_MANAGER` : The Bluetooth scanner could not be created. Try to restart the app or your device.
- `ERROR_INVALID_ADAPTER` : The Bluetooth stack could not be reached. Try to restart the app or your device.
- `ERROR_BLUETOOTH_NOT_ENABLED` : Bluetooth is not currently enabled. You should turn it on to be able to continue :)
- `ERROR_BLUETOOTH_PERMISSION_NEEDED` : Your app needs the `BLUETOOTH` permission
- `ERROR_BLUETOOTH_ADMIN_PERMISSION_NEEDED` : Your app needs `BLUETOOTH_ADMIN` permission
- `ERROR_LOCATION_PERMISSION_NEEDED` : Your app needs the `ACCESS_COARSE_LOCATION` or the `ACCESS_FINE_LOCATION` permission

To start scanning, use :
```java
    MixFaderScanner mixfaderScanner = MixFaderScanner.getInstance();
    mixfaderScanner.startScan();
```

To stop scanning, use :
```java
    MixFaderScanner mixfaderScanner = MixFaderScanner.getInstance();
    mixfaderScanner.stopScan();
```

# Receive scan results

Register and implement `MixFaderScanner.ScannerEventsListener` to know what's happening in the air :)

Registration :
```java
    mixfaderScanner.setScannerEventsListener(scannerEventsListener);
```

If you want to unregister the listener, you can pass `null` :
```java
    mixfaderScanner.setScannerEventsListener(null);
```

Implementation :
```java
    /**
     * Listens to {@link MixFaderScanner} events.
     */
    private MixFaderScanner.ScannerEventsListener scannerEventsListener = new MixFaderScanner.ScannerEventsListener() {
        @Override
        public void onMixFaderFound(MixFaderInterface mixFaderInterface) {
            // cool ! a mixfader was found nearby
        }

        @Override
        public void onMixfaderLost(MixFaderInterface mixFaderInterface) {
            // woah :/ a mixfader is not longer available
        }
    };
```