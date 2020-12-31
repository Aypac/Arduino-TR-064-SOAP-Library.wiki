Debug messages are intermittent messages of the code communicating it's current state. They help the programmer to understand which steps led up to a failure. Typically, different levels of details are used, dependent on the situation, as too many error messages can also be counterproductive and bury the relevant information. Generally I would advice to start at `DEBUG_WARNING` and if unexpected behavior occurs to be increased (and set back once the problem was solved). For production, `DEBUG_NONE` might be advisable.

The debug levels are:

```
DEBUG_NONE         ///< Print no debug messages whatsoever
DEBUG_ERROR        ///< Only print error messages
DEBUG_WARNING      ///< Only print error and warning messages`
DEBUG_INFO         ///< Print error, warning and info messages
DEBUG_VERBOSE      ///< Print all messages
```

After creating up the TR64 connection object (`TR064 connection(PORT, IP, fuser, fpass);`), you can set the debug level with this `connection.debug_level = DEBUG_VERBOSE;`.

You also might get WDT (watchdog timeout of the ESP8266/ESP32 core) errors, which can also affect long-term stability. The cause might be excessive debug messages in the `tr064.cpp` file. This can be prevented by reducing the `debug_level`. To check if this helps I recommend to first try `debug_level = DEBUG_ERROR;`.