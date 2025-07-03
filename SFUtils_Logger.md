Logging-related functions

## SafeLoggerFunction()

**sfutil.SafeLoggerFunction(namespace, loggervar, addonname)**

Returns a function to return a logger object (creating it if necessary first).
If a logger gets created, it will be enabled by default.
* namespace = the table that you want the logger object stored into. If this
        is not a table, we assume it is the name of the table that is found in _G.
        If it is a string, it will be used for the addonname parameter and the name of the
        table to find (or create) in _G.
* loggervar =  the name of the logger instance to use.
* addonname =  the name of the addon this logger object is associated with.

The function returned by this function runs quicker than sfutil.SafeLogger() because
the preliminary checking is done only before the function is created - not every time it runs.

## SafeLogger()

**function sfutil.SafeLogger(namespace, loggervar, addonname)**

Returns a logger object (creating it if necessary first)

Recommend that you create a specific logger function using [SafeLoggerFunction()](https://github.com/Shadowfen/LibSFUtils/wiki/SFUtils_Logger#sfutilsafeloggerfunctionnamespace-loggervar-addonname)
instead of using this function.
