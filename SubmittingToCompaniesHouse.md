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

* Assuming you have your _accounts.xhtml_ in a directory called _my-accounts/_ and _companies_house_filing/_ is a fellow child directory.
* Assuming you have copied 

cd into directory companies_house_filing.

copy config.json from companies-house-filing/   to ../my_accounts/ch-filing-config.json.  Later it will be identified to the tool via an argument.

## Verify Communications and Credentials with Companies House
[Verify comms with Companies House](CoHseVerifyComms)

## submitting accounts to Companies House
made-up-date is best set to the date the accounts were signed to - the end of the period.


**TBA**



# Tactics
* The password 'authentication' should not be exposed within any version control system.  Recommend following the same strategy as used with Corporation Tax password [See](corp_tax_passwords_and_version_control)



## Using version
[v0.3.0](https://github.com/cybermaggedon/companies-house-filing/releases/tag/v0.3.0)