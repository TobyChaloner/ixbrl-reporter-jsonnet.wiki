
The aim is to add a page of IR35 calculations.
This will have Earnings and expenses.  These will also be a part of the tax calculation
The page will also have a fixed boolean declaration that IR35 is applicable.

Will need to *include* the page

page is defined in ....
(copied from rnd-...)

boolean is set in ....

figures are declared in

## Where to set fixed values

in metadata-ct.jsonnet
```
{
...
    "tax": {
...
	"off-payroll-working-applicable": true,
    }
}
```
The above is used by 
```
		    {
			"id": "off-payroll-working-applicable",
...
			"key": "metadata.tax.off-payroll-working-applicable"
		    },
```

# to disable the page 
comment out the include and the OffPayroll values.

# Research

## looking at real-world/real-world/corptax.jsonnet
This pulls in the example page that is wanted ("research-dev-enhanced-expenditure")

It also pulls in the definition uk-corptax.libsonnet, which defines research-dev-enhanced-expenditure
```
local l = import "lib/uk-corptax.libsonnet";

...

// This block defines the report structure.  
local elts = {

...
    // Report elements
    "elements": [
        {

            // Composite: a container for multiple elements
            "element": "composite",

...
            // Elements in composite
            "elements": [

...
               {
                   "element": "research-dev-enhanced-expenditure"
               },
```

## in ixbrl-reporter-jsonnet/lib/uk-corptax.libsonnet

it defines components, for example
```
base + {
    components:: {
...
        "research-dev-enhanced-expenditure"(c)::
            local obj =
                import "uk-corptax/research-dev-enhanced-expenditure.libsonnet";
            obj.element(c),

```

The library itself is located in ixbrl-reporter-jsonnet/lib/uk-corptax

## Tactically
 adding an off-payroll-.... copy of the above successfully allowed a page to be defined.

## Still unsure of
in accts-ct.jsonnet seen
```
.replace_worksheet("rnd", {
```
Though this seems to be related to a different page.


# field values
[2025 CT600 reference](https://www.gov.uk/government/publications/corporation-tax-company-tax-return-ct600-2015-version-3)