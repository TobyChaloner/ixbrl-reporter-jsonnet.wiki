# IR35 'Off Payroll' worked example
_This is a worked example to add on to the Off-Payroll/IR35 line items into the Corporation Tax (CT) return._

This is based on the Corporate Tax return produced by HMRC's own tool (which they terminate in March of 3026).


## Overview. 

Needing to add line items onto the corperation tax (CT) return, which were seen in the 'HMRC tool generated return', to report IR35 caught turnover and expenses (costs).  Having discovered the HMRC xrbl tags than need to associated against these line items. Having discovered the xrpl-reporter tags associated with the HMRC xrbl tags. Having told xrbl-reporter that it needs to output these tags and in which CT section to output them. Having told xrbl reporter in which GnuCash accounts the associated information is to be retrieved from.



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

The following tags look sensible for Gross, net and deductions where the maths is Gross = (net + deductions)
1. taxonomy/ct-dpl.jsonnet:        "gross-turnover-off-payroll-working": "ct-comp:GrossTurnoverOffPayrollWorking",
1. taxonomy/ct-dpl.jsonnet:        "net-turnover-off-payroll-working": "ct-comp:NetTurnoverOffPayrollWorking",
1. taxonomy/ct-dpl.jsonnet:        "tax-nic-deductions-off-payroll-working": "ct-comp:TaxNICDeductionsOffPayrollWorking",

Does my interpretation look sensible (have I missed anything obvious)

Looking at this, I saw in my accounts generated via the HMRC online tool that there was a tick box checked to admit that Off Payroll (IR35) applied.  What value would I put in to this field, it looks like a boolean?
taxonomy/ct-dpl.jsonnet:        "off-payroll-working-applicable": "ct-comp:OffPayrollWorkingApplicable",
