# Issues

## RUNTIME ERROR: Dependency error A

I am seeing
```
RUNTIME ERROR: Dependency error A
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:(50:8)-(56:41)	function <anonymous>
...
	../ixbrl-reporter-jsonnet/lib/base.libsonnet:(165:13)-(171:7)	object <anonymous>
	During manifestation
```
```
    line_inputs +: {
...
	// added for Off Pay Roll reporting
	"tax-nic-deductions-off-payroll-working": [
	    "Expenses:Taxes:Off Payroll Working NI",
	    "Expenses:Taxes:Off Payroll Working PAYE",
	],
    },

    compound_inputs +: {
...
	"total-costs": [
...
	    "tax-nic-deductions-off-payroll-working",
	],

    },
```
I have not added any code anywhere else.

## RUNTIME ERROR: field does not exist: line
my_accounts/comps-ch.jsonnet:**8**:5-15	thunk <v>\
The **8** above gives the line with the issue

 the following was wrong
```
    accts.line("loans-from-directors", "Loans from directors").at_end(),
```
should have had in comps
```
    accts.library.line("loans-from-directors", "Loans from directors").at_end(),
```
