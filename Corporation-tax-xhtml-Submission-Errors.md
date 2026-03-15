##  requires a duration but its context contains an instant.

computation requires a duration eg
	.in_year()

## The item ...  is not dimensionally valid.
The hypercube ...  requires dimension ... BusinessNameDimension but it is not reported.

Add both
```
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("territory", "uk"),
```
eg
```
    accts.library.round("tax-nic-deductions-off-payroll-working-rounded",
	"Off Payroll Working Tax & NIC deductions (Rounded)")
	.in_year()
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("territory", "uk")
	.down(),
```