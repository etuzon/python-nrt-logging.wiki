Loggers contain one or more Stream Handlers.

### Supported log levels
* critical
* error
* warn
* info
* debug
* trace


## How to use a logger

### Print log

``` Python
logger.info('test 123')
```

### Increase/decrease log level manually

``` Python
logger.info('parent')
# Increase logger depth
logger.increase_depth()
logger.info('increased')
logger.info('same level')
# Decrease logger depth
logger.decrease_depth()
logger.warn('decrease')
logger.info('parent')
# Increase logger depth, and print log
logger.info('increased', manual_depth=ManualDepthEnum.INCREASE)
logger.info('same level')
# Decrease logger depth, and print log
logger.warn('decrease', manual_depth=ManualDepthEnum.DECREASE)
```

## Additional methods

### add_stream_handler(stream_handler: LoggerStreamHandlerBase, is_min_sh_logger_level: bool = True)
  
* **stream_handler:** Stream Handler.<br>
* **is_min_sh_logger_level:** In case is true, then logger level is min(logger log level, stream handler log level).

### update_log_level(log_level: LogLevelEnum, is_update_sh: bool = True)
* **log_level:** Logger log level
* **is_update_sh:** True: Update also Stream handlers with log_level. False: not update Stream Handlers with log_level.

### close_stream_handlers()
Close all Stream Handlers.