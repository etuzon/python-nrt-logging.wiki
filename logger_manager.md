logger_manager manager the loggers.<br>
<br>
_Remark: The variable should not be reinitiated._

### get_logger(name: str)
Create/get a logger.<br>

Get a logger or create a new logger in case a logger with that name not exists.
* **name:** Logger name.

``` Python
from nrt_logging.logger_manager import logger_manager.

logger = logger_manager.get_logger('Logger Name')
```

### close_logger(name: str)
Close logger.
* **name:** Logger name.

### close_all_loggers()
Close all loggers.

### set_config(file_path: str = None, config: dict = None)
Set loggers config.
* **file_path:** Configuration file.
* **config:** Configuration dictionary.<br>
<br>

See more information in [set_config](https://github.com/etuzon/Python-NRT-Logging/wiki/Configuration-file)
