The debug levels are:

```
DEBUG_NONE         ///< Print no debug messages whatsoever
DEBUG_ERROR        ///< Only print error messages
DEBUG_WARNING      ///< Only print error and warning messages`
DEBUG_INFO         ///< Print error, warning and info messages
DEBUG_VERBOSE      ///< Print all messages
```

After creating up the TR64 connection object (`TR064 connection(PORT, IP, fuser, fpass);`), you can set the debug level with this `connection.debug_level = DEBUG_VERBOSE;`.