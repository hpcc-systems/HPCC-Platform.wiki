New to the system, and looking for something small and/or fairly self-contained to work on?  The following is hopefully a list of potential changes which hopeully fit the bill.



##Code generator


* gh-467 A new dataset operator for extracting subsets of a stream

* Implement a costing algorithm for IHqlExpressions

* Add a user flag to keyed joins to indicate order does not need to be preserved.

* Optimize generation of return exists(...).  
  Simplest way would be to have a special target which when you assigned to it generated a return - but you need to
  be careful about assigning twice then.

* Allow link counted child rows as well as child datasets.

* Special case child datasets with a maxcount of 1 and just store a pointer.

* Expand implicit project code to work on child records.


##FileView2

* Revisit the field mapping transformations and allow them to define an arbitrary ecl function.
