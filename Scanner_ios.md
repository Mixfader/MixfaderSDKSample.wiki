# Scan for nearby Mixfader on iOS and macOS

The discover api on iOS and macOS is handle by the `MXFSession` class of the SDK. It's the entry point of the SDK. 

##Getting the session
The session is a singleton instance
```objc
   MXFSession *session = [MXFSession defaultSession]; 
```

##Start and terminate the session
Start the session will allocate a coreBluetooth session and setup the session for scanning Mixfader.
Passing true will allow coreBluetooth to show the iOS bluetooth power alert on the application.
```objc 
   [session startSession:true];
```

Terminate the session will disconnect from all the connected Mixfader, stop all process, dealloc all object and reset the session.
```objc 
   [session terminateSession];
```

##Scan for Mixfader
```objc
    [[MXFSession defaultSession] startScanWithDuration:duration change:^(MXFMixfaderInterface * _Nullable mixfader, NSError * _Nullable error) {
       // new mixfader or error
    }];
```
The duration parameter indicate to the session the scan operation duration (0 will make infinite scan)

```objc 
   [[MXFSession defaultSession] stopScanPeripheral:^(NSArray * _Nonnull mixfaders) {
     // all the mixfader found during the scan
   }];
```

##Events and Changes

The session can notify your class for events like scan operation, mixfader found, ble state update. 
```objc
/*!
 * @discussion add scan observer @see MXFSessionScanObserver
 */
- (void)addScanObserver:(nonnull id <MXFSessionScanObserver>)observer;

/*!
 * @discussion remove scan observer @see MXFSessionScanObserver
 */
- (void)removeScanObserver:(nonnull id <MXFSessionScanObserver>)observer;
```

```objc
@protocol MXFSessionScanObserver <NSObject>
@optional

- (void)sessionStartScan:(nonnull MXFSession *)session;

- (void)session:(nonnull MXFSession *)session didEndScan:(nonnull NSArray *)mixfaders;

- (void)session:(nonnull MXFSession *)session didScanMixfader:(nonnull MXFMixfaderInterface *)mixfader;

- (void)session:(nonnull MXFSession *)session didUpdateBLEState:(CBCentralManagerState)state;

@end
```

