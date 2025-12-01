# Expense Types

## Questions to look up
* "business-type": "management-expenses"
DPL when is an Expense a Management Expense


* "business-type": "company"
DPL when is an Expense a company Expense

* "business-type": "trade"
DPL when is an Expense a trade Expense

# Possible errors



## real- example

### Is there a typo on adjustments-entertainment or adjustments-entertaining

```
	.include_tags({
	    "adjustments-entertainment": "ct-comp:AdjustmentsEntertaining",  // typo ????

	.include_sign_reverse({
	    "adjustments-entertainment": false,  // is this a typo ??? See "adjustments-entertaining",

```

```

	entertaining: [
	    "Expenses:Entertainment"
	],
	
	"adjustments-entertaining": [
	    "Expenses:Entertainment"
	],
	"total-costs": [
	    "entertaining",  # ENTS

	"ct-trading-profits-raw": [
	    "adjustments-entertaining",  # ENTS  // is this a typo ???
```
