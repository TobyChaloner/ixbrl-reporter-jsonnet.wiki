# parse ixbrl

# ixbrl-dump

See the repo from cybermaggeddon

## linux install

[See repo Wiki](https://github.com/cybermaggedon/ixbrl-parse/wiki/xhtmlInRemoteDirectory_Ubuntu_Linux)

## using 
_assuming your xhtml output is in ../my-accounts/accts-ct.xhtml_
```
ixbrl-dump ../my-accounts/accts-ct.xhtml
```
It produced output like
```
Entity: 02844556 (http://www.companieshouse.gov.uk/)
    Instant: 2025-09-01
        Dimension: {http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}BusinessTypeDimension = {http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}Company
        - {http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}NameOfProductionSoftware: ixbrl-reporter
        - {http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}VersionOfProductionSoftware: 1.2.0
```

```
        Dimension: {http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}BusinessTypeDimension = {http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}Company
        - {http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}CompanyIsAPartnerInAFirm: false
        - {http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}FinancialYear1CoveredByTheReturn: 2025
        - {http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}FinancialYear2CoveredByTheReturn: 2025
        - {http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}OffPayrollWorkingApplicable: true
        - {http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}AdjustedTradingProfitOfThisPeriod: 0.0 (GBP)
        - {http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}TradingLossesBroughtForward: 0.0 (GBP)
```
