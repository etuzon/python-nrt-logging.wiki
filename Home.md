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

```
from nrt_logging.logger_manager import logger_manager.

logger = logger_manager.get_logger('Logger Name')
```

## Stream Handler

Stream handlers write output to stream (example: console, file).

> ff
> ddd




