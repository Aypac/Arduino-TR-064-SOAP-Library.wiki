## Prerequisite
1. Make sure that your ESP is directly connected¹ to the WIFI of the device hosting the TR-064 server (typically the router). You can do that by checking if the ESP shows up in the list of devices of the TR-064 server.
2. Make sure that your ESP is NOT using the guest WIFI.
3. Read and try to understand the error output of the ESP.
4. Make sure to run the [latest (release) version](https://github.com/Aypac/Arduino-TR-064-SOAP-Library/releases) of the library.
5. Check if the [the user rights for the account you created](https://github.com/Aypac/Arduino-TR-064-SOAP-Library/wiki/Q&A:-How-do-I-configure-my-Fritz!Box%3F) are sufficient.

_¹ in theory, it should not be a problem to be connected via a repeater, but better be safe and exclude this._

## Check hardware
A surprising amount of problems with µControllers occurs because they overheat, don't have sufficient power supply or the peripherals are misbehaving. I strongly recommend to test the code without any peripherals, try different power supplies, and make sure the code is not using too many resources. Manually checking the temperature of the µController can also help (touching the IC).

## Debug printouts
First of all, it is usually worth checking weather the lines you want to call are actually being called. This can easily be achieved by adding `Serial.println` directly after the command in question. Here, you can also easily check if variables really have the value you expect them to have.

## Check for error messages
`Serial.println` the return value of the function call to see, if there is an error and if it makes sense.
The [EspExceptionDecoder](https://github.com/me-no-dev/EspExceptionDecoder#arduino-esp8266esp32-exception-stack-trace-decoder-) can also be very helpful if working with ESP-family µControllers.

## Check the Fritz!Box log
Check the routers log. This can be accessed via the routers UI (usually via [192.168.178.1](http://192.168.178.1) or [fritz.box](http://fritz.box)) and then 'System->Event Log'. Here, you should see entries when the ESP logs in, when a call is placed (or could not be placed and if so an exact reason why), etc. This can be a very powerful tool!

## Check API call
Check your API call, as outlined [here](/Aypac/Arduino-TR-064-SOAP-Library/wiki/How-to-create-your-first-own-API-call).

## Check Issue and Wiki section on github
See if there is a fitting [Wiki-article](/Aypac/Arduino-TR-064-SOAP-Library/wiki) or [open issue](/Aypac/Arduino-TR-064-SOAP-Library/issues). Otherwise feel free to [open](https://github.com/Aypac/Arduino-TR-064-SOAP-Library/issues/new) one! Please also open an issue or write a wiki page, if you figured something out, you think others can benefit from.