
# Authentication - obtaining 

[Link to how to apply for presenter ID and authentication value](https://www.gov.uk/guidance/apply-to-file-with-companies-house-using-software)
* Follow the wizard, this toolkit does not require a credit account
  * presenter ID
  * presenter code

An email will arrive with the above

# Process

Assuming you have your accounts.xhtml in a directory called my_accounts/ and companies_house_filing/ is a fellow child directory.

cd into directory companies_house_filing.

copy config.json from companies-house-filing/   to ../my_accounts/ch-filing-config.json.  Later it will be identified to the tool via an argument.

## Initial test - get company info
_This is harmless, and tests your credentials and access_

editing ch-filing-config.json ...

For get-company-data, **made-up-date** has to be set to today's date.

The other dates don't seem to matter
```
    "made-up-date": "2026-02-04",
```
Check the following are set
```
    "test-flag": "0",
    "package-reference": "4047",
```



"presenter-id" is ?
"Your Companies House personal code" - **is used where**?

**Tip:** The file _state.json_ is important as its contains a counter.  It should be stored safely with your config and preserved as the counter gets updated.

```
source .venv/bin/activate
python -m ch_filing  -c ../my-accounts/ch-filing-config.json --state ../my-accounts/state.json  --get-company-data
```

## submitting accounts to Companies House

made-up-date is best set to the date the accounts were signed to - the end of the period.

**TBA**

# Errors
## python: not found
If you are using a python venv (virtual environment) - have you started it?
``` source .venv/bin/activate ```
## Exception: Authorisation Failure

Check your configuration to ensure the company number, and authentication code are correct.\
The above is pretty self explanatory, though on a positive note: it did mean the python ran, and a connection was attempted.

## Exception: Invalid testmode selected. You must use a test efiling presenter account and set the test mode.
The above does indicate that authorisation succeeded.

Set
```
    "test-flag": "0",
```
## Exception: Request date must be today's date or before 30/06/2016

Set the made-up-date to today
```
    "made-up-date": "2026-02-04",
```

## Exception: no such child: {http://www.govtalk.gov.uk/CM/envelope}Thoroughfare
Given that this is a return field, the comms has been proven, so submission attempt can proceed.

# Tactics
* Avoid editing the download from github of the submission code (by having config.json in a different location). **what**



## Using version
[v0.3.0](https://github.com/cybermaggedon/companies-house-filing/releases/tag/v0.3.0)