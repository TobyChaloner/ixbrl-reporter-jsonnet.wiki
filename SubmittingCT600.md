
## Installation
Assuming under a directory _accounts-ixbrl_ or something similar where ixbrl-reporter/ is also a subdirectory as is my-accounts/
```
git clone git@github.com:cybermaggedon/ct600.git ct600
```

## Dependencies
* [ixbrl-parse](https://github.com/cybermaggedon/ixbrl-parse)

## Error message


### ModuleNotFoundError: No module named 'ixbrl_parse' 
Need to install [ixbrl-parse](https://github.com/cybermaggedon/ixbrl-parse)

```
git clone git@github.com:cybermaggedon/ixbrl-parse.git ixbrl-parse
    export PYTHONPATH=$/path/to/ixbrl-parse//:$PYTHONPATH
    # Windows
    #set PYTHONPATH=C:\path\to\dirWithScripts\;%PYTHONPATH%
```

### ModuleNotFoundError: No module named 'number_parser'
* [install number-parser](https://pypi.org/project/number-parser/)

## Versions used
* ixbrl-parse 0.10.1
* ct600 1.4.2

