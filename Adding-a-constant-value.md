There was the need to declare something as having been agreed.

Motivation was to add the OffPayrollWorkingApplicable=true declaration to the Corporate Tax submission _front-page_.

# Observation
in 
xbrl-reporter/taxonomy/ct-dpl.yaml: 
there is the declaration
```
off-payroll-working-applicable: ct-comp:OffPayrollWorkingApplicable
```

# Changes
## ixbrl-reporter-jsonnet/lib/uk-corptax/front-page.libsonnet
_To add the place holder onto the front page_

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
_to set the value to true or false_

commented out rnd... and appended.
```
//	"rnd-additional-notification-submitted": true,
	"off-payroll-working-applicable": true,
    }
}
```
## Output
Success, 
1. In a web browser the xhtml contained the value and it could be set to true or false.  
2. Viewing the file in arelle showed 

In tab "Fact Table"
> ct02 - UK Trade
> > UK trade
> > > UK trade
> > > > Off Payroll Working

The value (in the current year) was able to be set to true or false.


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

