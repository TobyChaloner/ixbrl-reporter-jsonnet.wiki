# Treatment of a loan from a director

* a loan from a director is being reported, that is intended to be settled within 9 months.  
* looking at FRS102 for 2026 onwards, it looks like a note is required and the amount tagged in both Companies House and Corporation Tax return.

## accts-ch.jsonnet
_adding the ixbrl tag_ (the tag was identified through using the tool **arelle**, having loaded at the default xhtml file output.)
```
    // Configure accounts from the report structure at the start of this
    // file
    accounts:: $.library.from_element_def(elts, self)
...
	// Add custom iXBRL tags
        .include_tags({
	    "loans-from-directors": "uk-core:LoansFromDirectors",
	}),
```

## comps-ch.jsonnet
_Declaring the computation_
```
function(accts)
 [
...
    // Looking in arelle software 
    // In FRS102 -> 302 ... -> Notes on assets and liabilities -> Creditors -> Loans from related parties -> Loans from directors
    accts.library.line("loans-from-directors", "Loans from directors").at_end(),

```

## mapping-ch.jsonnet
_declaring where the value comes from in gnucash_ and accumulation(s)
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
_There is an hint on the internet that a note needs to explain whether the loan from the director is interest free or otherwise._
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

