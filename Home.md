##Developing the IOS app.

- **Requirements**
    1. Xcode
    2. SwiftCommandWS framework 

##Opening the cws connection:

```swift
import SwiftCommandWS
var cws : CommandWS?
cws = CommandWS(url: NSURL(string: "ws://52.3.72.192:3000/ws")!)
cws?.on("open") {
    self.lblConnected.text = "connected"
    self.btnConnect.enabled = true
}
```
