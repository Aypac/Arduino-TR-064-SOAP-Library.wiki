## Debug printouts
First of all, it is usually worth checking weather the lines you want to call are actually being called. This can easily be achieved by adding `Serial.println` directly after the command in question. Here, you can also easily check if variables really have the value you expect them to have.

## Check for error messages
`Serial.println` the return value of the function call to see, if there is an error and if it makes sense.

## Check the Fritz!Box log
Check the routers log. This can be accessed via the routers UI (usually via [192.168.178.1](http://192.168.178.1) or [fritz.box](http://fritz.box)) and then 'System->Event Log'. Here, you should see entries when the ESP logs in, when a call is placed (or could not be placed and if so an exact reason why), etc. This can be a very powerful tool!

## Check API call
Check your API call, as outlined [here](/Aypac/Arduino-TR-064-SOAP-Library/wiki/How-to-create-your-first-own-API-call).

## Check Issue and Wiki section on github
See if there is a fitting [Wiki-article](/Aypac/Arduino-TR-064-SOAP-Library/wiki) or [open issue](/Aypac/Arduino-TR-064-SOAP-Library/issues). Otherwise feel free to [open](https://github.com/Aypac/Arduino-TR-064-SOAP-Library/issues/new) one! Please also open an issue or write a wiki page, if you figured something out, you think others can benefit from.