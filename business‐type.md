# business-type and supplimentary data

When you create a comp for a line where the business-type is trade, you have to also provide business-name, loss-reform and territory: eg
```
  accts.library.line(
	"adjustments-exempt-dividends",
	"Tax exempt dividends income deducted"
  )
	.in_year()
	.reverse_sign()
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("loss-reform", "post-loss-reform")
	.segment("territory", "uk"),
```

When you create a comp for a line where the business-type is company, you don't provide extra segments

When you create a comp for a line where the business-type is management-expenses, you don't provide extra segments

