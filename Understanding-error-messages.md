(First draft, to be continued)

# What type of errors are there?
1. Library errors
2. HTTP errors
3. TR-064 errors
4. µController errros

## HTTP errors
See <a href="https://en.wikipedia.org/wiki/List_of_HTTP_status_codes">http error messages</a> for an overview.
We mostly get 500 errors, when the request is not valid in some way (e.g. asking for details of a device with an unknown MAC address).

## TR-064 errors
From [first steps user guide](https://avm.de/fileadmin/user_upload/Global/Service/Schnittstellen/AVM_TR-064_first_steps.pdf), unless otherwise stated.
<table>
<tr><th>Code</th><th>Meaning</th><th>Note</th></tr>
<tr><td>503</td><td>Service unavailable</td><td>The service may use HTTP status code 503 instead of 401 if too many unauthenticated requests from one client are made</td></tr>
<tr><td>401</td><td>Unauthorized, unknown or obsolete action</td><td></td></tr>
<tr><td>402</td><td>Number of arguments for an action is not as expected or an unexpected argument is used</td><td></td></tr>
<tr><td>606</td><td>Action not authorized</td><td>user is authenticated but has not the needed rights</td></tr>
<tr><td>866</td><td>Second factor authentication (2FA) required</td><td>Action needs 2FA (not supported by library yet)</td></tr>
<tr><td>867</td><td>2FA blocked</td><td>Action needs 2FA (not supported by library yet)</td></tr>
<tr><td>868</td><td>2FA busy</td><td>Action needs 2FA (not supported by library yet)</td></tr>
</table>

## µController errors
For ESPs see [here](https://github.com/SuperHouse/esp-open-rtos/wiki/Crash-Dumps) and The [EspExceptionDecoder](https://github.com/me-no-dev/EspExceptionDecoder#arduino-esp8266esp32-exception-stack-trace-decoder-) can also be very helpful if working with ESP-family µControllers.

**Possible fixes:**

a) First ensure you have a really good power supply. This often causes issues. You might have to try different ones.
If that does not help, this is tricky. If you believe it has something to do with this library, you can always [open an issue](https://github.com/Aypac/Arduino-TR-064-SOAP-Library/issues/new).

b) You also might get WDT (watchdog timeout of the ESP8266/ESP32 core) errors, which can also affect long-term stability. The cause might be excessive debug messages in the `tr064.cpp` file. This can be prevented by [reducing the `debug_level`](https://github.com/Aypac/Arduino-TR-064-SOAP-Library/wiki/What-are-the-debug-levels-and-how-can-I-get-more-messages/_edit), e.g. to none like this:
`debug_level = DEBUG_NONE;`