# Arelle
Arelle is a tool which allows you to inspect the ixbr tags.
It will also do a validation, which helps to check if the extra information 'dimensions' needed by some computations has been supplied.
Not sure how well it validates, but it is a great help.

## Running Validation checks
In Arelle, having loaded your xhtml; eg accts-ct.xhtml
Navigate Tools->Validation->Validate

# Arelle reported Validation errors

## Missing Dimensions "dimensionally not valid"
This is about the following message produced by Validation
```
[xbrldie:PrimaryItemDimensionallyInvalidError] Fact ct-comp:AdjustmentsDepreciation context ctxt-17 dimensionally not valid - accts-ct.xhtml 328
```
The above was deliberately forced by commenting out some known dimensions. \
The following valid computation in the real-world example
```
    accts.library.line(
	"adjustments-depreciation",
	"Depreciation expense added back"
    )
	.in_year()
	.reverse_sign()
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("loss-reform", "post-loss-reform")
	.segment("territory", "uk"),
```
was changed to 
```
    accts.library.line(
	"adjustments-depreciation",
	"Depreciation expense added back"
    )
	.in_year()
	.reverse_sign()
//	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("loss-reform", "post-loss-reform")
	.segment("territory", "uk"),
```
The result of Validation, then produced the 
```
ct-comp:AdjustmentsDepreciation context ctxt-17 dimensionally not valid - accts-ct.xhtml
```
Validation message.