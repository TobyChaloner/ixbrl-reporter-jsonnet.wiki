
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
pip install number-parser rdflib aiohttp 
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
python scripts/ct600-fill --ct600 ../my-accounts/CT600.pdf --spec ../my-accounts/spec.json --input ../my-accounts/form-values.yaml --output ../output.pdf
```
Assuming that the CT600.pdf in ct600-fill is the latest from [HMRC page with the CT600 form (2026)](https://www.gov.uk/government/publications/corporation-tax-company-tax-return-ct600-2015-version-3) and it has been downloaded to ../my-accounts/

Assuming spec.json has been copied from ct600-fill to  ../my-accounts/ and any tweaks to improve readability added.


Note spec.json is used to map CT600 entries to xy coords in the pdf.  
The Y values are from the bottom of the page.  
If they are annoyingly out, tweak them manually using spec.json.  Subtracting 1 or 2 is often enough.

# Build Error messages


## ModuleNotFoundError: No module named 'ixbrl_parse' 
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

## ModuleNotFoundError: No module named 'number_parser'
* [install number-parser](https://pypi.org/project/number-parser/)
```
pip install number-parser
```
## ModuleNotFoundError: No module named 'rdflib'
https://pypi.org/project/rdflib/
```
pip install rdflib
```
## ModuleNotFoundError: No module named 'aiohttp'
https://pypi.org/project/aiohttp/
```
pip install aiohttp
```
# upload response error messages
## <Text>Parsing Error : Element ' ... GatewayTest' has a value which does not match the fixed value defined in the DTD/Schema.</Text>
The test message url is pointing to live submission server.  Change in config file from\
"url": "https://transaction-engine.tax.service.gov.uk/submission",\
to\
"url": "https://test-transaction-engine.tax.service.gov.uk/submission",\

## <Text>Authentication Failure. The supplied user credentials failed validation for the requested service.</Text>

# XML errors
Cut and paste the XML into response.xml
```xmllint --format response.xml```

Or do something like (unix)
```
make ct-trial|grep '<' | xmllint --format  -
```


## cvc-minExclusive-valid: Value '0.00' is not facet-valid with respect to minExclusive '0.0' for type 'null'.
in your form-values.yaml, the referenced 0.0 entries need changing to a blank value (delete the 0.0 or 0.00).

Tip: Use ct600-fill tool to see hierarchy - Chapter and section.

# Resources
Google [Corporation Tax online service validation rules](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://assets.publishing.service.gov.uk/media/6627a971838212a903a7e617/CT-online-valid-rules-v1.17a.odt&ved=2ahUKEwjY8-GK_pyTAxUPUEEAHTBbM5gQFnoECA0QAQ&usg=AOvVaw13ucGwwAZnAqzwq3tYJ5CU)

# Makefile rules
```
JSONNET=../ixbrl-reporter-jsonnet
CT_SRC=$(wildcard my_accounts/*ct.jsonnet) my_accounts/off-payroll-working.jsonnet
CH_SRC=$(wildcard my_accounts/*ch.jsonnet) my_accounts/logo.jsonnet my_accounts/signature.jsonnet my_accounts/local-notes.libsonnet

accts-ct.xhtml: ${CT_SRC}
accts-ch.xhtml: ${CH_SRC}



ct-trial: accts-ct.xhtml ct-filing-config-TIL.json
	cd ../ct600 && export PYTHONPATH=../ixbrl-parse//:$$PYTHONPATH && python -m ct600 --config ../my-accounts/ct-filing-config-TIL.json --accounts ../my-accounts/accts-ch.xhtml --computations ../my-accounts/accts-ct.xhtml --form-values  ../my-accounts/form-values.yaml --submit


TMPF=/tmp/ct-trial.log
ct-trial-formatted: accts-ct.xhtml ct-filing-config-TIL.json   accts-ch.xhtml   ct600-fill
	cd ../ct600 && export PYTHONPATH=../ixbrl-parse//:$$PYTHONPATH && python -m ct600 --config ../my-accounts/ct-filing-config-TIL.json --accounts ../my-accounts/accts-ch.xhtml --computations ../my-accounts/accts-ct.xhtml --form-values  ../my-accounts/form-values.yaml --submit  > ${TMPF}
	# report if successful, or show the errors
	grep "was successful." ${TMPF} || ( grep  '<'  ${TMPF} | xmllint --format - )


ct600-fill:
	cd ../ct600-fill && export PYTHONPATH=../ixbrl-parse//:$$PYTHONPATH && python ct600_fill --ct600 ${CT600_TEMPLATE}  --spec ${CT600_SPEC} --input ../my-accounts/form-values.yaml --output ../output.pdf



# Create the Corporate Tax Credentials json file, used by ct600
# WARNING: ct-filing-config-TIL.json should not be version controlled, neither should credentials/ct-pw.jsonnet
# both contain a password
ct-filing-config-TIL.json:   credentials/ct-filing-config-TIL.jsonnet   credentials/ct-local-credentials.jsonnet   credentials/ct-pw.jsonnet
	jsonnet $<   > $@


# Create the Corporate Tax Credentials json file, used by ct600
# WARNING: ct-filing-config-live.json should not be version controlled, neither should credentials/ct-pw.jsonnet
# both contain a password
ct-filing-config-live.json:   credentials/ct-filing-config-live.jsonnet   credentials/ct-local-credentials.jsonnet   credentials/ct-pw.jsonnet
	jsonnet $<   > $@


# Create the Corporate Tax Credentials json file, used by ct600
# WARNING: ch-filing-config.json should not be version controlled, neither should credentials/ch-pw.jsonnet
# both contain a password
ch-filing-config.json: credentials/ch-filing-config.jsonnet    credentials/ch-local-credentials.jsonnet   credentials/ch-pw.jsonnet
	jsonnet $<   > $@




%.xhtml: %.json
	cp $< tmp_$<
	ixbrl-reporter $< report ixbrl > $@

%.json: ${TEMPLATE}/%.jsonnet
	jsonnet $< -J ${JSONNET}  > $@


```


# Assumptions
* You are running in a python Virtual Environment (venv)
* The tool _xmllint_ has been installed
* Your building your login credentials into ch-filing-config.json from a subdirectory called credentials

# Versions used
* ixbrl-parse 0.10.1
* ct600 1.4.3

