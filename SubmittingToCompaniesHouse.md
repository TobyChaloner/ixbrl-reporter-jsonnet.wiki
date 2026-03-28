# Install tool to support submission
_assuming you start in your directory .../my-accounts/_
## Ubuntu
```
cd ..
git clone https://github.com/cybermaggedon/companies-house-filing
```
## Windows
TBA
## Mac
TBA

---
Folder or directory structure looks like
```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
graph TD;
top[Containing directory]
top-->my-accounts;
top-->companies-house-filing;
top --> ixbrl-reporter;
top --> ixbrl-reporter-jsonnet;
```

# Authentication - obtaining 

[Link to how to apply to Companies House for presenter ID and presenter code](https://www.gov.uk/guidance/apply-to-file-with-companies-house-using-software)
* Follow the wizard, (Note that this toolkit does not require a credit account)

An email will arrive with both
  * presenter ID
  * presenter code

# Process

* Assuming you have your _accts.xhtml_ in a directory called _my-accounts/_ and _companies_house_filing/_ is a fellow child directory.
* Assuming you have followed [PrepareCompaniesHouseFile], so have the Makefile and credentials subdirectory.

Folder or directory structure assumed to look like
```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
graph TD;
top[Containing directory]
top-->my-accounts;
top-->companies-house-filing;
top --> ixbrl-reporter;
top --> ixbrl-reporter-jsonnet;
my-accounts-->my_accounts;
my-accounts-->credentials;
my-accounts-->real-world;
```

## Verify Communications and Credentials with Companies House
[Verify comms with Companies House](CoHseVerifyComms)

## submitting accounts to Companies House
made-up-date is best set to the date the accounts were signed to - the end of the period.



In the file _my-accounts/credentials/ch-local-credentials.jsonnet_ set the following dates
```
    "made-up-date": "2026-03-26", // For initial test the made-up-date should be the end of the period
    "date-signed": "2026-03-26",
    "date": "2026-03-26",
```
in a shell, run the following
```
cd my-accounts
make -f Makefile ch-trial
```


**TBA**



# Tactics
* The password 'authentication' should not be exposed within any version control system.  Recommend following the same strategy as used with Corporation Tax password [See](corp_tax_passwords_and_version_control)



## Using version
[v0.3.0](https://github.com/cybermaggedon/companies-house-filing/releases/tag/v0.3.0)