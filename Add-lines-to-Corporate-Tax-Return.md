# Working backwards. 
_This page shows workings, from what is needed on the Corporation Tax return, to collecting it from GnuCash_

My goal is to report off payroll income and outgoings expenses under the IR35 tax rules. I've discovered online that I need to use two ixbr codes which are: to do.

 In the ixbr reporter tool it has an internal code that maps to the ixbr code . So in the file in lib to do.

 I find the internal code that matches the ixbr I want. In the file to do;

 into the array to do

 we'll stop. I add the internal code for stop. The tool needs to know how to look this up in my GNUcash accounts.

 Into the metadata file I also need to add this code with the names of the accounts the accumulation of which provide the figure to be reported in the account

# Errors

# First
```
y_accounts/accts-ct.jsonnet -J ../ixbrl-reporter-jsonnet  > accts-ct.json
RUNTIME ERROR: Dependency error A
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:(50:8)-(56:41)	function <anonymous>
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:56:16-41	function <anonymous>
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:56:16-41	function <anonymous>
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:56:16-41	function <anonymous>
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:60:24-48	thunk <ord_map>
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:61:23-30	thunk <a>
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:61:8-31	function <anonymous>
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:61:8-31	function <anonymous>
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:65:26-51	thunk <dep_order>
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:66:26-35	thunk <a>
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:66:8-37	function <anonymous>
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:66:8-37	function <anonymous>
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:78:8-24	function <anonymous>
	../ixbrl-reporter-jsonnet/lib/base.libsonnet:(31:20)-(34:7)	thunk <comps>
	../ixbrl-reporter-jsonnet/lib/base.libsonnet:37:21-26	object <anonymous>
	../ixbrl-reporter-jsonnet/lib/base.libsonnet:(165:13)-(171:7)	object <anonymous>
	During manifestation	
make: *** [Makefile:30: accts-ct.json] Error 1
```
The above happens following a mappings *tag* having been added to *line_inputs*.  And then at the point when this tag is added to any  compound_inputs eg 	"total-costs"
## Answer
the bit that you're missing is to define the computation.  That happens in comps.jsonnet or comps-ct.jsonnet...