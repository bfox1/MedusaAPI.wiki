The JsLibrary is an Object passed through your execute function. 

# Introduction
What you will need to do to prep your command.js file is to ensure these following are in your script. 

```javascript
var commandName = "testName";

var permNode = "perm.node";

var execute = function(JsLibrary)
{
 //code code code
JsLibrary.sendMessage("Hello World!");
}
```

Once we have this, you should be good to to Start Programming!

# Methods

### JsLibrary.getParamArgs()
* Returns LinkedList<\String>. Please advise, this is Deprecated and was only intended for Testing Purposes.

### JsLibrary.sendMessage(String message)
* Invoke this method to send a Message to a Channel. 
* This should be used if you intend to send a Message