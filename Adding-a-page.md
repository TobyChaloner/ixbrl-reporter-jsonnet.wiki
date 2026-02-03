
The aim is to add a page of IR35 calculations.
This will have Earnings and expenses.  These will also be a part of the tax calculation
The page will also have a fixed boolean declaration that IR35 is applicable.

Will need to *include* the page

page is defined in ....
(copied from rnd-...)

boolean is set in ....

figures are declared in


## to disable the page 
comment out the include and the OffPayroll values.

# Research
in accts-ct.jsonnet, it loads from ixbrl-reporter-jsonnet/
```
local l = import "lib/uk-corptax.libsonnet";
```
in ixbrl-reporter-jsonnet/lib/uk-corptax.libsonnet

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

