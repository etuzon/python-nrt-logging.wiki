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

### Logger snapshot (new from version 1.3.0)
### snapshot(methods_depth: int = 1,  manual_depth: ManualDepthEnum = ManualDepthEnum.NO_CHANGE)
Logger snapshot prints local methods and self variables values to log.<br>

_Remarks:_
* _logger will print snapshot in TRACE level._<br>
* _variables need to support \_\_str\_\_ so their output will be useful._<br>

#### Take a snapshot of  LogSnapshot methods
``` Python
class LogSnapshot:
    j = 4
    k = 5
    __logger: NrtLogger

    def __init__(self):
        self.__logger = logger_manager.get_logger(NAME_1)

    def a(self):
        lcl = 6
        self.__logger.warn(f'lcl: {6}')
        self.__logger.info(
            'Print a method snapshot as a child of previous log')
        self.__logger.snapshot(manual_depth=ManualDepthEnum.INCREASE)
        self.b(lcl)

    def b(self, b_var: 1):
        self.j = b_var
        self.__logger.info('Print b method snapshot')
        self.__logger.snapshot()
        self.c()

    def c(self):
        self.__logger.info(
            'Print snapshot of method and parent methods (3 levels)')
        self.__logger.snapshot(methods_depth=3)
```

#### Initiate logger and run LogSnapshot method
``` Python
from examples.demo_classes.demo_classes import LogSnapshot, NAME_1
from nrt_logging.log_level import LogLevelEnum
from nrt_logging.logger_manager import logger_manager
from nrt_logging.logger_stream_handlers import \
    ConsoleStreamHandler, LogStyleEnum


sh = ConsoleStreamHandler()
# Snapshot will be printed in TRACE level
sh.log_level = LogLevelEnum.TRACE
sh.style = LogStyleEnum.LINE
logger = logger_manager.get_logger(NAME_1)
logger.add_stream_handler(sh)
log_snapshot = LogSnapshot()
log_snapshot.a()

```

#### Output
``` YAML
- log: 2022-11-26 14:50:02.159787 [WARN] [demo_classes.py.LogSnapshot.a:75] lcl: 6
- log: 2022-11-26 14:50:02.161332 [INFO] [demo_classes.py.LogSnapshot.a:76] Print a method snapshot as a child of previous log
  children:
    - log: |
        2022-11-26 14:50:02.163381 [TRACE] [demo_classes.py.LogSnapshot.a:78] 
        Frame: demo_classes.py.LogSnapshot.a
        Method vars:
          lcl: 6
        self:
          _LogSnapshot__logger: <nrt_logging.logger.NrtLogger object at 0x0000019B4ED743D0>
          j: 4
          k: 5
        
      children:
        - log: 2022-11-26 14:50:02.164381 [INFO] [demo_classes.py.LogSnapshot.b:83] Print b method snapshot
        - log: |
            2022-11-26 14:50:02.166367 [TRACE] [demo_classes.py.LogSnapshot.b:84] 
            Frame: demo_classes.py.LogSnapshot.b
            Method vars:
              b_var: 6
            self:
              _LogSnapshot__logger: <nrt_logging.logger.NrtLogger object at 0x0000019B4ED743D0>
              j: 6
              k: 5
            
          children:
            - log: 2022-11-26 14:50:02.168362 [INFO] [demo_classes.py.LogSnapshot.c:88] Print snapshot of method and parent methods (3 levels)
            - log: |
                2022-11-26 14:50:02.170379 [TRACE] [demo_classes.py.LogSnapshot.c:90] 
                Frame: demo_classes.py.LogSnapshot.c
                Method vars:
                
                self:
                  _LogSnapshot__logger: <nrt_logging.logger.NrtLogger object at 0x0000019B4ED743D0>
                  j: 6
                  k: 5
                ========================================================================
                Frame: demo_classes.py.LogSnapshot.b
                Method vars:
                  b_var: 6
                self:
                  _LogSnapshot__logger: <nrt_logging.logger.NrtLogger object at 0x0000019B4ED743D0>
                  j: 6
                  k: 5
                ========================================================================
                Frame: demo_classes.py.LogSnapshot.a
                Method vars:
                  lcl: 6
                self:
                  _LogSnapshot__logger: <nrt_logging.logger.NrtLogger object at 0x0000019B4ED743D0>
                  j: 6
                  k: 5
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