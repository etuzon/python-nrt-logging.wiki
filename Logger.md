Loggers contain one or more Stream Handler.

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

```
logger.info('parent')
logger.increase_depth()
logger.info('increased')
logger.info('same level')
logger.decrease_depth()
logger.warn('decrease')
logger.info('parent')
logger.info('increased', manual_depth=ManualDepthEnum.INCREASE)
logger.info('same level')
logger.warn('decrease', manual_depth=ManualDepthEnum.DECREASE)
```