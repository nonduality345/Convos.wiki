# Paging Methodology

Paging in the system can be achieved using three specific query string variables:

Parameter Name | Parameter Type | Description
---------------|----------------|------------
_index_ | Integer >= 0 | The index of the page to retrieve. Pages are zero based, so the first page starts at index 0.
_count_ | Integer >= 1 | The number of objects per page
_before_ | DateTime | The upper bound on the date created of the objects to retrieve. This value should be in ISO 8601 format

The _before_ parameter generally should reflect the minimum value for the date created of the set of objects 