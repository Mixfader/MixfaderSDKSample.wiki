# Name

## The feature
You can use the following material to manage the name of MixFader

## Rename MixFader
```java
    mixFaderInterface.rename("My MixFader");
```

## Check if a name complies with MixFader constraints
```java
    final int error = mixFaderInterface.validateName(name);
    if (error != MixFaderInterface.NAME_VALID) {
        // Display error on UI
    } else {
        mixFaderInterface.rename(name);
    }
```

## Retrieve the current MixFader name
```java
    final String name = mixFaderInterface.getName();
```

## Listen for name events
```java
    mixFaderInterface.registerNameListener(mixfaderNameListener);
```

```java
    mixFaderInterface.unregisterNameListener(mixfaderNameListener);
```

Implementation :
```java
private MixFaderNameListener mixfaderNameListener = new MixFaderNameListener() {
    @Override
    public void onMixFaderNameChanged(MixFaderInterface mixFaderInterface, final String name) {
        // Called when the Mixfader name changed
    }
};
```