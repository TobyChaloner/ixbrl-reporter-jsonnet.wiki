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

