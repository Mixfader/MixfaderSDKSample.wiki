# Connection

You can use the following material to manage your connection with MixFader.
Please keep in mind that this is mandatory to be able to interact with plenty of MixFader features.

### Connect your device to MixFader
* **Android**
```java
    mixFaderInterface.connect();
```
* **iOS**
```objc
   typedef NS_ENUM(NSUInteger, MXFConnectEvent) {
	     CONNECT_START,
	     CONNECT_SUCCESS,
	     CONNECT_FAIL,
	     DISCONNECT_START,
	     DISCONNECT_END,
   };

   [mixfaderInterface connectWithCompletion:^(MXFConnectEvent event, NSError * _Nullable error) {
   
   }];
```

### Close the connection
* **Android**
```java
    mixFaderInterface.disconnect();
```
* **iOS**
```objc
   [mixfaderInterface disconnectWithCompletion:^(MXFConnectEvent event, NSError * _Nullable error) {

   }];
```

### Check whether the device is connected to MixFader
* **Android**
```java
    final boolean connected = mixFaderInterface.isConnected();
```
* **iOS**
```objc
   BOOL connected = mixfaderInterface.connected;
```

### Check whether the device is already involved in a connection process with MixFader    
* **Android**
```java
    final boolean connecting = mixFaderInterface.isConnecting();
```
* **iOS**
```objc
   BOOL connecting = mixfaderInterface.connecting;
```

### Check if MixFader is still nearby
* **Android**
```java
    final boolean available = mixFaderInterface.isAvailable();
```
* **iOS**
```objc
   BOOL available = mixfaderInterface.available;
```
***
## Listen for connection events
You can register / unregister for connection events.

#### Android
Implement `MixFaderConnectionListener` :
```java
private MixFaderConnectionListener mixfaderConnectionListener = new MixFaderConnectionListener() {
    @Override
    public void onMixFaderConnectionStarted(MixFaderInterface mixFaderInterface) {
        // Called when the connection process started
    }

    @Override
    public void onMixFaderConnected(MixFaderInterface mixFaderInterface) {
        // Called when the connection process ended successfully
    }

    @Override
    public void onMixFaderConnectionFailed(MixFaderInterface mixFaderInterface) {
        // Called when the connection process failed
    }

    @Override
    public void onMixFaderDisconnected(MixFaderInterface mixFaderInterface) {
        // Called when the connection ended
    }
};
```
And don't forget to register/unregister it !
```java
    //register
    mixFaderInterface.registerConnectionListener(mixfaderConnectionListener);
    //unregister
    mixFaderInterface.unregisterConnectionListener(mixfaderConnectionListener);
```

#### iOS
Implement `MXFConnectObserver` :
```objc
@protocol MXFConnectObserver <NSObject>
@optional
- (void)mixfaderDidStartConnect:(nonnull MXFMixfaderInterface *)mixfader;

- (void)mixfaderDidConnect:(nonnull MXFMixfaderInterface *)mixfader;

- (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didDisconnect:(nullable NSError *)error;

- (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didFailConnect:(nullable NSError *)error;

- (void)mixfader:(nonnull MXFMixfaderInterface *)mixfader didChangeAvailability:(BOOL)available;

@end
```
And don't forget to register/unregister it !
```objc
    //register
    [mixFaderInterface addConnectionObserver:mixfaderConnectionObserver];
    //unregister
    [mixFaderInterface removeConnectionObserver:mixfaderConnectionObserver];
```