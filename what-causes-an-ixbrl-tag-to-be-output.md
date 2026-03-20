**DRAFT**


There are several ways of getting a value emitted to a report. e.g.
* Values appear in a worksheet,
* Fact table value,
* The 'expansion' feature used to insert values into custom components,
* Document metadata which puts a value in a 'hidden' part of the report

In all of the above, the values get tagged if the tag is known

a value can be tagged in multiple places. An example is in the FRS102 report, the company name appears in many places.  On the balance sheet, in the final notes.  Also every page has the company name in the header.  These values are all tagged with the company name.

Its likely that this is 'feature' of iXBRL in that when the same tag appears in multiple places the application can choose to link the values e.g. it makes it easier to see that the output of one computation becomes the input to a computation on a different page

* Value in a worksheet comes from a computation
* Fact table values are configurable - it can come from a config item or a computation
* Expansion values are defined by metadata and can be config or computation