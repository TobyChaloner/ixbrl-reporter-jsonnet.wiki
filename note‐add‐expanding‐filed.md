# Add an expanding field to a note
_I want to add depreciation percentage and have the percentage in my meta data_

I need to declare 
**depreciation-percentage**
referenced in the cut down example below

```
{
    element(c)::
    {
	with_id(id):: self + { id: id },
	kind: "page",
	elements: [
            {
		// HTML element
		"kind": "html",
		"root": 
                {
                    "tag": "div",
                    "content": [

			// Standard page header
		    	local obj = import "lib/frs102/header.libsonnet";
			obj.element(
			    c,
			    // This is the heading
			    "Notes to the accounts",
			    "expand:For the year ended ~[period-end]"
			),
...
			{
			    "tag": "div",
			    "content": [
				{
		    		    "tag": "p",
				    "content": "expand:Computer equipment 	- ~(depreciation-percentage)% on reducing balance" +
				    "."
				}
```