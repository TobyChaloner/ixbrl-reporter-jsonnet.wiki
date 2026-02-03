
<details>
<summary>Taxonomy schema</summary>
A taxonomy is a means to hierachically classify a series of related decomposable concepts.

The schema defines how these are to be communicated/represented.

Have a google of Taxonomy and schema
</details>


# territory
When should one declare territory against a line?
<details>
<summary>uk</summary>
</details>


# business-type
When should one declare business-type against a line?
<details>
<summary>trade</summary>
</details>

<details>
<summary>management-expenses</summary>
</details>

<details>
<summary>company</summary>
</details>


# items
<details>
<summary>Anonymous dimension</summary>

The only technical innovation in the DPL taxonomies is the introduction of an ‘anonymous’ dimension,
the ‘Detailed analysis’ dimension. Aside from the ‘Total items’ default tag, this contains the tags ‘Item1’ through to ‘Item 40’. The dimension may be used with any line item tag in the DPL taxonomies. It allows users to tag individual data items for which no specific tag exists in the DPL taxonomy.

<a href="https://assets.publishing.service.gov.uk/media/5a7f9dc6ed915d74e33f7845/dpl-guide.pdf">Detailed Profit and Loss XBRL Taxonomies – User Guide</a>
Section 3.1
</details>


<details>
<summary>Detailed analysis dimension</summary>

See Anonymous dimension
</details>

<details>
<summary>Item1 tag</summary>

See Anonymous dimension
</details>



<details>
<summary>Hypercubes</summary>

There are 2 hypercubes.
We are only likely to be interested in the ‘Detailed profit and loss [Hypercube]’.

Detailed P&L data must only be tagged with dimension tags from dimensions contained in the Detailed P&L Hypercubes.
The two Hypercubes for Detailed P&L data are ‘Detailed profit and loss [Hypercube]’ and ‘Detailed profit and loss account reserve [Hypercube]’. (The latter Hypercube is only in the GAAP DPL taxonomy.)

<a href="https://assets.publishing.service.gov.uk/media/5a7f9dc6ed915d74e33f7845/dpl-guide.pdf">Detailed Profit and Loss XBRL Taxonomies – User Guide</a> Section 3.2
</details>

<details>
<summary>dimension tags</summary>

Each Hypercube has its own set of 'dimension tags'.  Some useful ones are:-

* Activity eg ‘Mining and quarrying’
* Expense type - This distinguishes, where required, between cost of sales, distribution costs and administrative expenses.
* Detailed analysis - The use of this ‘anonymous’ dimension enables the tagging of information for which no specific tag exists in the DPL taxonomies.
</details>


monetary tag
* It can be a fact,
* It can be a computation that is added to an accounting figure
