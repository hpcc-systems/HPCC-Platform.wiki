New to the system, and looking for something small and/or fairly self-contained to work on?  The following is hopefully a list of potential changes which hopeully fit the bill.



##Code generator


* gh-467 A new dataset operator for extracting subsets of a stream

* New operator: DATASET(count, transform(COUNTER)).

* Add a user flag to keyed joins to indicate order does not need to be preserved.

* Optimize generation of return exists(...).  
  Simplest way would be to have a special target which when you assigned to it generated a return - but you need to
  be careful about assigning twice then.

* Allow link counted child rows as well as child datasets.

* Special case child datasets with a maxcount of 1 and just store a pointer.

* Finish support for utf8 fields.

More complex:

* Make dataset size-field configurable.

* Allow datasets and strings etc to configure whether they are prefixed with a count/length or size.  
  Main complication is the number of places that would need to be changed.

* Allow length/size for a dataset/string to be separated from the data.  
  Would improve packing and alignment, but the representation is tricky.

* Add an attribute to all activities (especially piperead, random, user-functions) which allow it to reference a expression which inidcates the scope it should be evaluated in.

* Optimize multiple aggregates on the same dataset - e.g., count(ds(a=x)), count(ds(a=y)) into a single loop when done inline.

* Better resourcing of inline dataset operations

* Implement a costing algorithm for IHqlExpressions

* Expand implicit project code to work on child records.

* Allow much more flexiblity in out of line user-functions.

##PARSE

* Allow UTF8 strings to be processed efficiently (creating DFAs etc.)

* Revisit the tomita parser and allow it to use a more general lexer.

* Rethink the pattern/token/rule approach of the tomita parser and allow it to be used interchangably with the regex parser.

##FileView2

* Revisit the field mapping transformations and allow them to define an arbitrary ecl function.
