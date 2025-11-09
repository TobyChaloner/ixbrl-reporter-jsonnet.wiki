KEEP

# Working backwards. 
_This page shows workings, from what is needed on the Corporation Tax return, to collecting it from GnuCash_

My goal is to report off payroll income and outgoings expenses under the IR35 tax rules. I've discovered online that I need to use two ixbr codes which are: to do.

 In the ixbr reporter tool it has an internal code that maps to the ixbr code . So in the file in lib to do.

 I find the internal code that matches the ixbr I want. In the file to do;

 into the array to do

 we'll stop. I add the internal code for stop. The tool needs to know how to look this up in my GNUcash accounts.

 Into the metadata file I also need to add this code with the names of the accounts the accumulation of which provide the figure to be reported in the account