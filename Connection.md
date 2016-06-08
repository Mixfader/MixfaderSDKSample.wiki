# Connection

## The feature
You can use the following material to manage your connection with MixFader.
Please keep in mind that this is mandatory to be able to interact with plenty of MixFader features.

## Connect your device to MixFader
```java
    mixFaderInterface.connect();
```

## Close the connection
```java
    mixFaderInterface.disconnect();
```

## Check whether the device is connected to MixFader
```java
    final boolean connected = mixFaderInterface.isConnected();
```

## Check whether the device is already involved in a connection process with MixFader    
```java
    final boolean connecting = mixFaderInterface.isConnecting();
```

## Check if MixFader is still nearby
```java
    final boolean available = mixFaderInterface.isAvailable();
```

## Listen for connection events
```java
    mixFaderInterface.registerConnectionListener(mixfaderConnectionListener);
```

```java
    mixFaderInterface.unregisterConnectionListener(mixfaderConnectionListener);
```

Implementation :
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