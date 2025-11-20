There are two elements: 
### line_inputs
 maps lines to Gnucash accounts
Mapping Gnucash "Income/Interest Income" to a line on the P&L called interest-received
```
	"interest-received": [
	    "Income:Interest Income"
	],
```
Mapping Gnucash "Expenses/Administration and office expenses" to a line on the P&L called office
```
	office: [
	    "Expenses:Administration and office expenses"
	],
```
Declaring a line on the P&L called pensions that will be 0.00
```
	pensions: [
	],
```

### composite_inputs
 maps groups/sums to input computations.