**Native macOS implementation**. 
In macOS BLE API implemented by CoreBluetooth framework. This is same CoreBluetooth as on iOS, so implementation of peripheral and central roles (advertiser/scanner) is identical to iOS version. 

**Chrome extension**.  
For communication with BLE devices Chrome provides [chrome.bluetoothLowEnergy](https://developer.chrome.com/apps/bluetoothLowEnergy)  API. This API works only on ChromeOS, so it not suitable for our purposes. 

Except of chrome.bluetoothLowEnergy API Chrome provides [chrome.bluetooth](https://developer.chrome.com/apps/bluetooth) API. Although this API available for macOS, it provides poor possibilities. With this API we can’t implement peripheral role, so we can only send funds but not receive it.   

_Possible solution_. From 61 version Chrome supports [ES6 modules](https://developers.google.com/web/updates/2017/09/nic61). Importing such module to Chrome extension gives as access to the BLE resources. 

Useful links:
1. [ES6 modules in chrome extension](https://medium.com/front-end-hacking/es6-modules-in-chrome-extensions-an-introduction-313b3fce955b)
2.  [ES6 module for communication with BLE devices](https://github.com/1oginov/bluetooth-terminal#new-bluetoothterminalserviceuuid-characteristicuuid-receiveseparator-sendseparator)