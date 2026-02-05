
## Reference
[HMRC page with the CT600 form 2025](https://www.gov.uk/government/publications/corporation-tax-company-tax-return-ct600-2015-version-3)


## Installation
Assuming under a directory _accounts-ixbrl_ or something similar where ixbrl-reporter/ is also a subdirectory as is my-accounts/
```
git clone git@github.com:cybermaggedon/ct600.git ct600
```

## Dependencies
* [ixbrl-parse](https://github.com/cybermaggedon/ixbrl-parse)

## Running
Run in the ct600 directory.

Assuming your data is in a different directory eg ../my-accounts.  

Assuming ixbrl-parse is in ../ixbrl-parse



```
cd ct600
export PYTHONPATH=../ixbrl-parse//:$PYTHONPATH
python -m ct600 --computations ../my-accounts/accts-ct.xhtml --output-form-values > ../my-accounts/form-values.yaml
```

## Verification 
Using the viewer ct600-fill
```
git clone git@github.com:cybermaggedon/ct600-fill.git ct600-fill
pip install PyPDF2
export PYTHONPATH=.//:$PYTHONPATH
pip install reportlab
cd ct600-fill
python scripts/ct600-fill --input ../my-accounts/form-values.yaml --output ../output.pdf
```
Assuming that the CT600.pdf in ct600-fill is the latest from [HMRC page with the CT600 form (2026)](https://www.gov.uk/government/publications/corporation-tax-company-tax-return-ct600-2015-version-3)


Note ct600-fill uses a spec.json which has PDF xy coords for the position of the fields on the form. 
The Y values are from the bottom of the page.  
If they are annoyingly out, tweak them manyally using spec.json.  Subtracting 1 or 2 is often enough.

## Error message


### ModuleNotFoundError: No module named 'ixbrl_parse' 
Need to install [ixbrl-parse](https://github.com/cybermaggedon/ixbrl-parse)

```
git clone git@github.com:cybermaggedon/ixbrl-parse.git ixbrl-parse
```
linux
```
    export PYTHONPATH=$/path/to/ixbrl-parse//:$PYTHONPATH
```

Windows

```
    set PYTHONPATH=C:\path\to\dirWithScripts\;%PYTHONPATH%
```

### ModuleNotFoundError: No module named 'number_parser'
* [install number-parser](https://pypi.org/project/number-parser/)
```
pip install number-parser
```
### ModuleNotFoundError: No module named 'rdflib'
https://pypi.org/project/rdflib/
```
pip install rdflib
```
### ModuleNotFoundError: No module named 'aiohttp'
https://pypi.org/project/aiohttp/
```
pip install aiohttp
```
## Assumptions
You are running in a python Virtual Environment (venv)

## Versions used
* ixbrl-parse 0.10.1
* ct600 1.4.2

