#Mixfader Interface

The MixfaderInterface is the software image of the Mixfader hardware. The MixfaderInterface is build around modules, where each modules has control of an unique functionality of the Mixfader.


##Modules
Name | Description | Wiki
:-------: | :--------: | :--------:
Battery | read, notify, ask for update and check the current battery state of Mixfader | [More information](https://github.com/Mixfader/MixfaderSDKSample/wiki/Battery)
Button | read, notify the current button state of Mixfader | [More information](https://github.com/Mixfader/MixfaderSDKSample/wiki/Button)
Calibration | The calibration module allow you to recalibrate the fader bounds | [More information](https://github.com/Mixfader/MixfaderSDKSample/wiki/Calibration)
Color | Each Mixfader has a presenting color, the module allow you to change this color | [More information](https://github.com/Mixfader/MixfaderSDKSample/wiki/Color)
Connection | connect, disconnect, connecting, the connect module will give you the control on the connection process | [More information](https://github.com/Mixfader/MixfaderSDKSample/wiki/Connection)
Crossfader | handling all crossfader operations are made from this module | [More information](https://github.com/Mixfader/MixfaderSDKSample/wiki/Crossfader)
Information | Give you important information such as serial number...| [More information](https://github.com/Mixfader/MixfaderSDKSample/wiki/Information)
Led | just for fun make the Mixfader led blink (blue and red) | [More information](https://github.com/Mixfader/MixfaderSDKSample/wiki/Led)
Name | get and Change the name of the Mixfader | [More information](https://github.com/Mixfader/MixfaderSDKSample/wiki/Name)
RSSI | notify, read, the current value of the signal strength | [More information](https://github.com/Mixfader/MixfaderSDKSample/wiki/RSSI)
Statistics | Give you an idea of the Mixfader utilisation | [More information](https://github.com/Mixfader/MixfaderSDKSample/wiki/Statistics)

# System architecture
Each module may use a Listener/observer pattern to notify your classes with the latest data. 

