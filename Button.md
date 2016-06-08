# Button

## The feature
You can use the following material to manage the button of MixFader

## Retrieve the current button state
```java
    final boolean buttonPushed = mixFaderInterface.isButtonPushed();
```

## Listen for button events
```java
    mixFaderInterface.registerButtonListener(mixfaderButtonListener);
```

```java
    mixFaderInterface.unregisterButtonListener(mixfaderButtonListener);
```

Implementation :
```java
private MixFaderButtonListener mixfaderButtonListener = new MixFaderButtonListener() {
    @Override
    public void onMixFaderButtonStateChanged(MixFaderInterface mixFaderInterface, final boolean isPushed) {
        // Called when the mixfader button state changed    
    }
};
```