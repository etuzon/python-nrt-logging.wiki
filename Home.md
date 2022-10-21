# NRT Logging

Hierarchical logging help to group logs that are related to the same code flow.

Logging fields can be in Yaml format or in Line format.

In addition to automatic hierarchy and manual hierarchy are supported.

## logger_manager

logger_manager manager the loggers.
_Remark: The variable should not be reinitiated._

## Logger

Loggers contain one or more Stream Handler

### Create/get logger

```Python
from nrt_logging.logger_manager import logger_manager.

logger = logger_manager.get_logger('Logger Name')
```

## Stream Handler

Stream handlers write output to stream (example: console, file).

### Stream Handlers Types

|       Name         |    Description       |
|--------------------|----------------------|
|ConsoleStreamHandler| Write logs to console|
|FileStreamHandler   | Write logs to file   |

### Create Stream Handler

``` Python
from nrt_logging.logger_stream_handlers import \
    ConsoleStreamHandler, FileStreamHandler

# Create console Stream Handler
c_sh = ConsoleStreamHandler()
# Create file Stream Handler
f_sh = FileStreamHandler()
```

### Configure Stream Handler

|Name | Type       | Supported by Stream Handler| Description|
|-|-|-|-|
|style|LogStyleEnum|All|Log style will be line (LogStyleEnum.LINE) or YAML style (LogStyleEnum.YAML)<br>Default: LogStyleEnum.LINE|
|log_level|LogLevelEnum|All|Stream Handler log level. only logs that are in level from SH level will be printed<br>Default: LogLevelEnum.INFO|



