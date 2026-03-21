# IR35 'Off Payroll' worked example
_This is a worked example to add on to the Off-Payroll/IR35 line items into the Corporation Tax (CT) return._

This is based on the Corporate Tax return produced by HMRC's own tool (which they terminate in March of 3026).


## Overview. 

Needing to add line items onto the corperation tax (CT) return, which were seen in the 'HMRC tool generated return', to report IR35 caught turnover and expenses (costs).  Having discovered the HMRC xrbl tags than need to associated against these line items. Having discovered the xrpl-reporter tags associated with the HMRC xrbl tags. Having told xrbl-reporter that it needs to output these tags and in which CT section to output them. Having told xrbl reporter in which GnuCash accounts the associated information is to be retrieved from.

## Bottom line
The UK HMRC does not want to apply double taxation, they also want to collect all that they should.  On the basis that the client must collect PAYE and NI taxes, and the moneys paid are net of tax, I prefer the DLA Directors Loan Account approach.  Keeping anything in this account net of tax, so can be distributed.  
The 'HMRC tool generated return' nicely separated the inputs and outputs which were under OPW from 'Income and Expenses'. Using this ixbrl-reporter tool the OPW inputs and outputs are mixed with 'Income and Expenses'.  Since under OPW (IR35) rules the formulae 'Gross Turnover OPW' - 'Deductions from gross turnover... - (this is salary + PAYE + NI)' = 0 in theory; the Corporation Tax able income (assuming no other trading) will be zero.  The end result is the same.

## Working backwards. 

I need to look up the internal tags in the file lib **to do**. 

I need to add these tags into the file to do. Within the array **to do**. 

I then need to map the tag to the account I'm storing the information in in GNU cache. 

Naturally I then need to populate GnuCash with the information.

# note

I think I need to maintain an example set of account so I can use them to post XPS from

.
# xrbl tags
## Off-Payroll (IR35) line items

The following tags look sensible for Gross, net and deductions where the maths is net = (Gross - Deductions)
1. taxonomy/ct-dpl.jsonnet:        "gross-turnover-off-payroll-working": "ct-comp:GrossTurnoverOffPayrollWorking",
1. taxonomy/ct-dpl.jsonnet:        "net-turnover-off-payroll-working": "ct-comp:NetTurnoverOffPayrollWorking",
1. taxonomy/ct-dpl.jsonnet:        "tax-nic-deductions-off-payroll-working": "ct-comp:TaxNICDeductionsOffPayrollWorking",

Does my interpretation look sensible (have I missed anything obvious)

Looking at this, I saw in my accounts generated via the HMRC online tool that there was a tick box checked to admit that Off Payroll (IR35) applied.  What value would I put in to this field, it looks like a boolean?
taxonomy/ct-dpl.jsonnet:        "off-payroll-working-applicable": "ct-comp:OffPayrollWorkingApplicable",
* See [Adding a constant value](Adding-a-constant-value)

Resources
* [off-payroll-worked-example](https://www.accountingweb.co.uk/any-answers/off-payroll-worked-example) - Accountants having a discussion.
* [OPW how the worker accounts for and reports monies drawn from their intermediary](https://www.gov.uk/hmrc-internal-manuals/employment-status-manual/esm10030)
* [OPW prevention of double taxation](https://www.gov.uk/hmrc-internal-manuals/employment-status-manual/esm10024)
* [OPW public sector information](https://www.gov.uk/government/publications/off-payroll-working-in-the-public-sector-reform-of-the-intermediaries-legislation-technical-note/off-payroll-working-in-the-public-sector-reform-of-the-intermediaries-legislation-information-for-agents)



## Objective

CT600
* Report in CT600 the tags required for Corp Tax
* There is no Corp Tax on Income subject to IR35 Off Payroll rules as it has suffered tax.
* Report any undistributed funds as a Liability: LoanFromDirector (incoming rules), possibly need to have a balanced Balance sheet.
* OffPayrollWorkingApplicable needs to be set to true.

Companies House
* Report the balance sheet undistributed funds (liability) 
* Report Cash in bank that has not been distributed.

## Analysis

## Issue where Net Pay, not yet distributed over year end, needs recording as a liability that needs to be distributed.


### Solution 1

Simplest solution is to empty bank account of NetPay prior to year end.

### Solution 2

Assuming not all is distributed over the year end.

Net Pay could go into LoanFromDirector account for distribution (it has already suffered tax).
> _On Accounting Web there are multiple opinions on how to distribute this (including non-tax able dividends and Directors Loan Account etc)._

Undistributed funds appear as a credit on LoanFromDirector(-) and debit(+) from Bank Account.

### Issue where does net = gross - deductions, get calculated

Gnucash could do calc, but then the gross and deductions either sit in Revenue tree or in Expenses tree.
This is not pretty.  Gross should be under Revenue (Income) tree and deductions under Expenses.
This restricts the calculation of the net to be done in the ixbrl-reporter toolkit.
