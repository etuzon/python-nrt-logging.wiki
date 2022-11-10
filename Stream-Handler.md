Stream handlers write output to stream (example: console, file).


### Stream Handlers Types

|       Name         |    Description       |
|--------------------|----------------------|
|ConsoleStreamHandler| Write logs to console|
|FileStreamHandler   | Write logs to file.<br>**Example:** FileStreamHandler(file_path='log/file/path.txt')|

### Create Stream Handler

``` Python
from nrt_logging.logger_stream_handlers import \
    ConsoleStreamHandler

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
|is_limit_file_size|bool|FileStreamHandler|Is log file will be limited by size.|
|max_file_size|int|FileStreamHandler|Log file maximum size.<br>**Default:**10 MB (10,000,000)|
|files_amount|int|FileStreamHandler|Amount of log archive files|
|is_zip|bool|FileStreamHandler|log archive files be zipped in case it true, else they will not be zipped|