# Dimensions

looking in the json produced by processing the jsonnet.\
There are lost of _facts_ that refer to a context.\
The context is one place where dimensions are declared.

_See tools for viewing these in the output_

Examples of contexts include
* "trade-period" - this has 4 segments inc post-loss-reform
* "report-date" - just "business-type": "company" segment\
              "instant": "metadata.accounting.date",
* "report-period" -  "business-type": "company" segment\
		"period": "metadata.accounting.periods.0", segment


eg of reference
```
                        "facts": [
                           {
                              "context": "report-date",
```

Some examples of the builtin definition of contexts (that can be referenced from else where)
```
      "taxonomy": {
         "contexts": [
...
           {
               "from": "business",
               "id": "report-date",
               "instant": "metadata.accounting.date",
               "segments": [
                  {
                     "business-type": "company"
                  }
               ]
            },
            {
               "from": "business",
               "id": "trade-period",
               "period": "metadata.accounting.periods.0",
               "segments": [
                  {
                     "business-name": "metadata.business.company-name"
                  },
                  {
                     "business-type": "trade"
                  },
                  {
                     "loss-reform": "post-loss-reform"
                  },
                  {
                     "territory": "uk"
                  }
               ]
            }
         ],
```

# Tools

cybermaggenen's tool ixbrl-parse is really good for viewing these in the accts-ct.xhtml output.  See **TBA**
