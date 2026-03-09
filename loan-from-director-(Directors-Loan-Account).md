# Treatment of a loan from a director

looking at FRS102 for 2026 onwards, it looks like a note is required and the amount tagged in both Companies House and Corporation Tax return.

## comps-ch.jsonnet
```
function(accts)
 [
...
    // Looking in arelle software 
    // In FRS102 -> 302 ... -> Notes on assets and liabilities -> Creditors -> Loans from related parties -> Loans from directors
    accts.library.line("loans-from-directors", "Loans from directors").at_end(),

```

## mapping-ch.jsonnet
```
    line_inputs +: {
...
       "loans-from-directors": [
           "Liabilities:Current Liabilities:Directors Loan Account",
        ],
```
```
    compound_inputs +: {
...
        // on balance sheet as Creditors: falling due within one year
        "creditors-within-1-year": [
            "trade-creditors",
            "other-creditors",
	    "loans-from-directors",
        ],

```


## localnotes.jsonnet
There is an hint that a note needs to explain whether the loan from the director is interest free or otherwise.
```
			    // Add the employee counts note
                            "element": $.employeecountsnote(c)
...
			},
			{
...
			    "content": [
...                               
                               // Heading for this notes
                               {
                                   "element": {
                                       "kind": "noteheading",
                                       "title": "Related party disclosures",
                                       "level": 1
                                   }
                               },
                               {
                                   "tag": "p",
                                   "content": "Loans from directors are non-interest bearing."
                               },
```

