# overview

This example is going to work backwards.\

I want to declare my **Off Payroll Working** (OPW) National Insurance (NI) as a Corporate Tax deductible expense.
I have the NI in a Gnucash account.

HMRC want to have ixrbl tags to show the calculations.
I want to provide them with ixrbl tagged figures to show return figures.

## Terms and Concepts

<details>
<summary></summary>
</details>

<details>
<summary>minimum iXBRL tagging list</summary>
HMRC publishes various Taxonomies (lists of iXBRL tags) for things like dpl, uk-core etc.<br>
If you have a line item which corresponds to a tag in the minimum list, it must be tagged, but if the item is in the extended list.  Then tagging is optional.  The is set out in <a href="https://www.gov.uk/government/publications/xbrl-tagging-when-what-and-how-to-tag">HMRC xbrl-tagging-when-what-and-how-to-tag</a>
</details>

<details>
<summary>taxonomy - The ‘dictionaries’ containing the unique XBRL tags</summary>
The taxonomy (list) has elements (descriptions of tags).<br>
<a href="https://www.gov.uk/government/publications/xbrl-tagging-when-what-and-how-to-tag">HMRC xbrl-tagging-when-what-and-how-to-tag</a>
</details>

<details>
<summary>sign reversal - expenses</summary>
HMRC want expenses, reported through iXRBL, to have a positive value.  Gnucash stores expenses as a negative number. <p>
in file <strong>ixbrl-reporter-jsonnet/taxonomy/ct-dpl.jsonnet</strong>: <br>  
All commonly used expense account identifiers are listed.  Any identity in this set will have its sign reversed, so it changes from a negative number to a positive number.

```
    "sign-reversed": {
        "accountancy": true,
        "administrative-expenses": true,
        ...
    },
```
When adding a new expense, it should be included in the above set, using the function include_sign_reverse(...).  eg
```
.include_sign_reverse({
            ...
            "opw-tax-ni": true,
        ...
    }),
```
</details>


* identifier - the ixbrl-reporter-jsonnet ID of the line to be added to the output corporation tax report.
<details>
<summary>segment(map, map-key) - associate a dimension with an identity </summary>

segment(x,y) - is a lookup in ixbrl-reporter-jsonnet/taxonomy/ct-dpl.jsonnet\
eg `.segment("expense-type", "administrative-expenses")` \
performs a look up on the following

```
        "expense-type": {
            "dimension": "dpl:ExpenseTypeDimension",
            "map": {
                "cost-of-sales": "dpl:CostSales",
                "distribution-costs": "dpl:DistributionCosts",
                "administrative-expenses": "dpl:AdministrativeExpenses"
            }
        },
```
This appears to associate more detailed information with an ixbrl tag
</details>

<details>
<summary>ixbrl tag - inline eXtensible Business Reporting Language (iXBRL)</summary>
HMRC: Corporation Tax customers will have to file their Company Tax returns online, with accounts and computations in Inline eXtensible Business Reporting Language (iXBRL) format.<br>
The taxonomy (list) has elements (descriptions of tags).<br>
<a href="https://www.gov.uk/government/publications/xbrl-tagging-when-what-and-how-to-tag">HMRC xbrl-tagging-when-what-and-how-to-tag</a>

</details>

* dimension - 
* item - differentiates (by placing lines in separate dimensions) lines that are related to the same ixbrl tag.
  * ct item range 1-8
  * dpl item range 1-16
* computation - the calculation, which account it accumulates into, the year it takes pounds pence transactions from.
the segment which is??
* dpl - Detailed Profit & Loss account

# Need to add a line to the P&L and separately associate the line with and xrbl tag
Found the following in taxonomy/ct-dpl.jsonnet: \
"tax-nic-deductions-off-payroll-working": "ct-comp:TaxNICDeductionsOffPayrollWorking",\
The description suggests that I need to report the accumulation of both the OPW NI and OPW TAX on the same line.

1. Define the internal identifier for this line eg "opw-tax-ni"
1. define the human readable label for this line eg "Off Payroll TAX NI Deduction"
1. 