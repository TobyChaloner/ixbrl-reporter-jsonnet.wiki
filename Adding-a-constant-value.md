In this case, there was the need to declare something as having been agreed.
This is about adding a declaration to the _front-page_.

Motivation was to add the OffPayrollWorkingApplicable declaration to the Corporate Tax submission.

# Changes
## Research
in 
xbrl-reporter/taxonomy/ct-dpl.yaml: 
there is the declaration
```
off-payroll-working-applicable: ct-comp:OffPayrollWorkingApplicable
```

## ixbrl-reporter-jsonnet/lib/uk-corptax/front-page.libsonnet

Copied existing _"id": "partner-in-a-firm",_
and Appended
```
		    {
			"id": "off-payroll-working-applicable",
			"description": "Off Payroll Working Applicable",
			"field": "-",
			"context": "report-period",
			"kind": "config-bool",
			"key": "metadata.tax.off-payroll-working-applicable"
		    },
```

## in my_accounts/metadata-ct.jsonnet

commented out rnd... and appended.
```
//	"rnd-additional-notification-submitted": true,
	"off-payroll-working-applicable": true,
    }
}
```
## Output
Success, 
1. The xhtml visible in a viewer it had value true and when set false - it had value false.  
2. Viewing the file in arelle showed 

In tab "Fact Table"
> ct02 - UK Trade
> > UK trade
> > > UK trade
> > > > Off Payroll Working

The value true/false in the current year.


# Notes on things
## ixbrl-reporter-jsonnet/lib/uk-corptax/front-page.libsonnet
* id - The id doesnt have to be unique. It's a lookup into the taxonomy, but I think you can have multiple facts with the same ID.  If the id isn't represented in the taxonomy, a field doesnt get tagged
* field - number from CT600 or "-" for nothing obvious
* kind - config-bool converts 'Yes' to true, or true to true
* Key - eg "metadata.tax.off-payroll-working-applicable" from off-payroll-working-applicable: ct-comp:OffPayrollWorkingApplicable


# Template

ixbrl-reporter-jsonnet/real-world

was used as a template to progress from.
* IXBRL_REPORTER_JSONNET_GIT_VER=v1.2.1
* IXBRL_REPORTER_GIT_VER=v1.2.0

# Garbage below

## in meta data file
tags and their value can be added to the end of the **tax** structure

## Why the tax section:
The tax section states the following...
> tax: Corporation tax specific information including UTR and financial year periods
```
    "tax": {
        "utr": "8596148860",
...
        "rnd-claim-notification-submitted": true,
        "rnd-additional-notification-submitted": true
    }
```