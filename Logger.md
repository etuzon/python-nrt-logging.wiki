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