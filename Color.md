# Color

## The feature
You can use the following material to manage the color of MixFader

## Set MixFader color
```java
    mixFaderInterface.setColor(color);
```

## Retrieve the current MixFader color
```java
    final int color = mixFaderInterface.getColor();
```

## Listen for color events
```java
    mixFaderInterface.registerColorListener(mixfaderColorListener);
```

```java
    mixFaderInterface.unregisterColorListener(mixfaderColorListener);
```

Implementation :
```java
private MixFaderColorListener mixfaderColorListener = new MixFaderColorListener() {
    @Override
    public void onMixFaderColorChanged(MixFaderInterface mixFaderInterface, final int color) {
        // Indicates that the MixFader color has changed
    }
};
```