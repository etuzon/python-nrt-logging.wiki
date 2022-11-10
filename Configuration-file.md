log_manager config file in YAML style.<br>
Configure loggers and stream handlers.

parameters are inherited. Parameters that are deeper in YAML file will be taken.

**Example:** In case 'style' will be configured in 'stream_handlers' and in 'loggers' levels,<br>
then the parameter in 'stream_handlers' will be taken, because it is at a deeper level.<br>
In case the parameter will be configured in the 'loggers' level and not in the 'stream_handlers' level,<br>
then 'stream_handlers' will inherit the parameter value from the logger.


### Parameters
|Name|Level|Optional/Required|Description|
|-|-|-|-|
|log_level|all|Optional|Stream Handler log level.<br>**Values:** CRITICAL, ERROR, WARN, INFO, DEBUG, TRACE.<br>**Default:** INFO|
|style|all|Optional|Stream Handler log style.<br>**Values:** yaml, line.<br>**Default:** line|
|date_format|all|Optional|Date format|in datetime style|
|log_line_template|all|Optional|Log line template when stream handler is in line style|
|log_yaml_elements|all|Optional|List of log yaml elements when stream handler is in YAML style.<br>**Values in list:** date, log_level, path, method, line_number, message|
|is_limit_file_size|all|Optional|Is log file size limited.<br>**Values:** true, false.<br>**Default:** false|
|max_file_size|all|Optional|Maximum size of log file.<br>Used only if is_limit_file_size is true.<br>**Values:** [Number] [size unit].<br>**Examples:** '100000 B', '1500 KB', '100 MB', '10 GB', '1 TB'.<br>**Default:** '10 MB'| 
|files_amount|all|Optional|Archives log files amount.<br>Used only if is_limit_file_size is true.<br>**Values:** >= 0<br>**Default:** 10|
|is_zip|all|Optional|Is zip archive file.<br>**Values:** true, false.<br>**Default:** false.|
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
is_limit_file_size: bool
max_file_size: str
files_amount: int
is_zip: bool
loggers:
  - name: str
    log_level: str
    style: str
    date_format: str
    log_line_template: str
    log_yaml_elements: list
    is_limit_file_size: bool
    max_file_size: str
    files_amount: int
    is_zip: bool
    stream_handlers:
      - type: str
        file_path: str
        log_level: str
        style: str
        date_format: str
        log_line_template: str
        log_yaml_elements: list
        is_limit_file_size: bool
        max_file_size: str
        files_amount: int
        is_zip: bool
```

### Add configuration file to logger_mananger

``` Python
logger_manager.set_config(file_path='config/file/path.yaml')
```

### Examples of configuration files

#### Same Stream Handler in 2 loggers. (See Stream Handler name)
``` YAML
loggers:
  - name: TEST1
    log_level: INFO
    stream_handlers:
      - type: console
        name: sh_name
        log_level: DEBUG
        style: line
        log_line_template: 'Test $log_level$ $message$'
  - name: TEST2
    log_level: DEBUG
    stream_handlers:
      - type: console
        name: sh_name
```

#### Limit file size and zip archives
``` YAML
loggers:
  - name: TEST1
    stream_handlers:
      - type: file
        file_path: temp/log_test_1.txt
        log_level: DEBUG
        style: line
        is_limit_file_size: true
        max_file_size: '1 MB'
        files_amount: 2
        is_zip: true
```

You can find more examples in [GitHub code](https://github.com/etuzon/Python-NRT-Logging/tree/main/baseline/config_files)