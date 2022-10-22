# NRT-Logging

Hierarchical logging help to group logs that are related to the same code flow.

Log style can be styled in Yaml format or in Line format.

#### Example of output in YAML format
```YAML
---
date: 2022-10-21 21:20:49.658272
log_level: WARN
path: demo_classes.py.A
method: a1
line_number: 32
message: Message 1
children:
  - date: 2022-10-21 21:20:49.666366
    log_level: INFO
    path: demo_classes.py.Child
    method: child_1
    line_number: 16
    message: Child 1
    children:
      - date: 2022-10-21 21:20:49.675316
        log_level: INFO
        path: demo_classes.py.Child
        method: child_2
        line_number: 20
        message: Child 2
``` 

#### Example of output in LINE format
```YAML
- log: 2022-10-21 21:30:16.361425 [INFO] [manual_hierarchy_line_logging.py.<module>:13] main level log
  children:
    - log: 2022-10-21 21:30:16.367386 [INFO] [manual_hierarchy_line_logging.py.<module>:15] child 1
      children:
        - log: 2022-10-21 21:30:16.373975 [INFO] [manual_hierarchy_line_logging.py.<module>:17] child 1_1
    - log: 2022-10-21 21:30:16.380979 [INFO] [manual_hierarchy_line_logging.py.<module>:19] child 2
- log: 2022-10-21 21:30:16.387013 [INFO] [manual_hierarchy_line_logging.py.<module>:21] continue main level
```
Automatic hierarchy and manual hierarchy are supported.

* **Automatic hierarchy:** Logs hierarchy is determined by the level of the method in the Stack Trace
* **Manual hierarchy:** Logs in the same methods hierarchy are determined by the user

## logger_manager

logger_manager manager the loggers.<br>
_Remark: The variable should not be reinitiated._

## Logger

Loggers contain one or more Stream Handler

### Supported log levels
* critical
* error
* warn
* info
* debug
* trace

### Create/get logger

``` Python
from nrt_logging.logger_manager import logger_manager.

logger = logger_manager.get_logger('Logger Name')
```

### How to use a logger

#### Print log
``` Python
logger.info('test 123')
```

#### Increase/decrease log level manually
``` Python
logger.info('parent')
logger.increase_depth()
logger.info('increased')
logger.info('same level')
logger.decrease_depth()
logger.warn('decrease')
```

``` Python
logger.info('parent')
logger.info('increased', manual_depth=ManualDepthEnum.INCREASE)
logger.info('same level')
logger.warn('decrease', manual_depth=ManualDepthEnum.DECREASE)
```

## Stream Handler

Stream handlers write output to stream (example: console, file).

### Stream Handlers Types

|       Name         |    Description       |
|--------------------|----------------------|
|ConsoleStreamHandler| Write logs to console|
|FileStreamHandler   | Write logs to file.<br>**Example:** FileStreamHandler(file_path='log/file/path.txt')|

### Create Stream Handler

``` Python
from nrt_logging.logger_stream_handlers import \
    ConsoleStreamHandler, FileStreamHandler

# Create console Stream Handler
c_sh = ConsoleStreamHandler()
# Create file Stream Handler
f_sh = FileStreamHandler(file_path='./path/log_name.txt')
```
### Add Stream Handler to logger

``` Python
logger.add_stream_handler(sh)
```

### Configure Stream Handler

|Name | Type       | Supported by Stream Handler| Description|
|-|-|-|-|
|style|LogStyleEnum|All|Log style will be line (LogStyleEnum.LINE) or YAML style (LogStyleEnum.YAML).<br>**Default:** LogStyleEnum.LINE|
|log_level|LogLevelEnum|All|Stream Handler log level. only logs that are in level from SH level will be printed.<br>**Default:** LogLevelEnum.INFO|
|log_date_format|LogDateFormat|All|Date format in datetime format.<br>**Default:** '%Y-%m-%d %H:%M:%S.%f'.<br>**Example:**```log_date_format = LogDateFormat(date_format='%Y-%m-%d')```  |
|log_yaml_elements|LogYamlElements|All|Elements in YAML style log.<br>**Example:**```log_elements=LogYamlElements(yaml_elements={LogElementEnum.DATE, LogElementEnum.LOG_LEVEL})```|
|log_line_template|str|All|Log line template in LINE style. The supported keys are line_format in LogElementEnum.<br>**Example:** ```f'{LogElementEnum.DATE.line_format} {LogElementEnum.LOG_LEVEL.line_format} {LogElementEnum.MESSAGE.line_format}'```|
|close||FileStreamHandler|Close Stream Handler.|

## Configuration file

log_manager config file in YAML style.<br>
Configure loggers and stream handlers.

parameters are inherited. Parameters that are deeper in YAML file will be taken.

**Example:** In case 'style' will be configured in 'stream_handlers' and in 'loggers' levels, then the parameter in 'stream_handlers' will be taken because it is at a deeper level. In case the parameter will be configured in 'loggers' level and not in 'stream_handlers' level, then 'stream_handlers' will inherit the parameter value from the logger.


### Parameters
|Name|Level|Optional/Required|Description|
|-|-|-|-|
|log_level|all|Optional|Stream Handler log level.<br>**Values:** CRITICAL, ERROR, WARN, INFO, DEBUG, TRACE|
|style|all|Optional|Stream Handler log style.<br>**Values:** yaml, line|
|date_format|all|Optional|Date format|in datetime style|
|log_line_template|all|Optional|Log line template when stream handler is in line style|
|log_yaml_elements|all|Optional|List of log yaml elements when stream handler is in YAML style.<br>**Values in list:** date, log_level, path, method, line_number, message|
|loggers|main|Required|loggers list|
|name|logger|Required|Logger name|
|stream_handlers|logger|Required|Stream Handlers list|
|type|stream handler|Required|Stream handler type.<br>**Values:** console, file|
|file_path|stream handler|Optional|File path for stream handler that writes to file|


### Structure
``` YAML
log_level: str
style: str
date_format: str
log_line_template: str
log_yaml_elements: list
loggers:
  - name: str
    log_level: str
    style: str
    date_format: str
    log_line_template: str
    log_yaml_elements: list
    stream_handlers:
      - type: str
        file_path: str
        log_level: str
        style: str
        date_format: str
        log_line_template: str
        log_yaml_elements: list
```

### Add configuration file to logger_mananger

``` Python
logger_manager.set_config(file_path='config/file/path.yaml')
```
