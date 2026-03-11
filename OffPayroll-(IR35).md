# Off Payroll Notes

## Objective

CT600
* Report in CT600 the tags required for Corp Tax
* There is no Corp Tax on Income subject to IR35 Off Payroll rules as it has suffered tax.
* Report any undistributed funds as a Liability: LoanFromDirector (incoming rules), possibly need to have a balanced Balance sheet.

Companies House
* Report the balance sheet undistributed funds (liability) 
* Report Cash in bank that has not been distributed.

## Analysis

## Issue where Net Pay needs recording as a liability that needs to be distributed.

Net Pay could go into LoanFromDirector account for distribution (it has already suffered tax).
> _On Accounting Web there are multiple opinions on how to distribute this._

### Solution 1

Simplest solution is to empty bank account of NetPay prior to year end.

### Solution 2

Assuming not all is distributed over the year end.

* Constraints:
  * CT600 needs tagged LoanFromDirector (from 2026/2027)
  * CT600 needs tagged 
    * gross-turnover-off-payroll-working
    * net-turnover-off-payroll-working
    * tax-nic-deductions-off-payroll-working

Bookkeeping illustration

|R:Gross|E:NetPay|E:PAYE|E:NI|L:LFD|A:Bank|Notes|
|---|---|---|---|---|---|:---|
|+10k|-6k|-3k|-1k|||Notified of invoice |
|||||-6k|+6k|Received NetPay|
|||||+6k|-6k|Settled NetPay dept|

_Note the numbers above are simplified for the purpose of the analysis_\
_Note the tax-nic-deductions-off-payroll-working is not in Gnucash, but calculated within ixbrl_\
Key: 
* R: Revenue (Income), E: Expense, L: Liability, A: Asset
* Gross: gross-turnover-off-payroll-working
* NetPay: Off Payroll Working Net Pay
* PAYE: Off Payroll Working PAY (PAYE deducted by client)
* NI: Off Payroll Working employee NI (NI deducted by client)
* LFD: Loan From Director


NB The employer NI is not in calculation.  It was handled by client (in my case).  And is not included in the Gross figure.

tax-nic-deductions-off-payroll-working = (Net Pay + PAYE + NI)\
_cannot recall where I saw that this included NetPay, the name is ambiguous._

net-turnover-off-payroll-working = gross-turnover-off-payroll-working - tax-nic-deductions-off-payroll-working

Note I have seen Assets:Loan From Director and Liabilities:Loan From Director. The generic term Loan From Director can be ambiguous. In 2026 a tag LoanFromDirector was apparent, which is used here.  HMRC seems to be bringing in a 33.3% tax on long loans to directors, possibly even short term ones, not really sure and not really interesting to this analysis.





