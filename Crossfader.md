# Crossfader

## The feature
You can use the following material to manage all what is about the crossfader values coming from MixFader.

## Enable crossfader data notifications
```java
    mixFaderInterface.setCrossfaderNotificationEnable(true);
```

The current state is given by :
```java
    mixFaderInterface.isNotificationEnable()
```

## Reverse the crossfader orientation ('Hamster' mode)
```java
    mixFaderInterface.setCrossfaderOrientationReverse(true);
```

The current state is given by :
```java
    mixFaderInterface.isOrientationReverse()
```

## Manage the notification mode
```java
    mixFaderInterface.setCrossfaderNotificationMode(MixFaderInterface.NOTIFICATION_ALWAYS);
```

You can use :
- `MixFaderInterface.NOTIFICATION_ALWAYS` to always receive the crossfader current value
- `MixFaderInterface.NOTIFICATION_ON_VALUE_CHANGED` to receive the crossfader value only when its value changed

## Listen for crossfader events
```java
    mixFaderInterface.registerCrossfaderListener(mixFaderCrossfaderListener);
```

```java
    mixFaderInterface.unregisterCrossfaderListener(mixFaderCrossfaderListener);
```

Implementation :
```java
private MixFaderCrossfaderListener mixFaderCrossfaderListener = new MixFaderCrossfaderListener() {
    @Override
    public void onCrossfaderValueChanged(MixFaderInterface mixFaderInterface, final float crossfaderValue) {
        // Called when the application received a crossfader data from the mixfader
    }
};
```