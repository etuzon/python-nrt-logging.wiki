### Version 1.3.0
 * **Add support in logger snapshot.**<br>
   This feature allows snapshot method local and class variables values.<br>
   Use can also snapshot upper stack levels, meaning method, and parent methods variables values.

### Version 1.2.0
* **Add the same Stream Handler in multiple loggers.**<br>
  The feature is useful in case several classes print log to the same Stream Handler (That print to the same log),<br>
  and the user wants to decrease the log level (for example from INFO to DEBUG) only for one class.
* **Limit logger file size, split, and zip log files.**<br>
    The default log file size is 10MB.<br>

### Version 1.1.0
* **Add support for a configuration file.**
