[Stamps](Stamp) can be Implemented with a "[abstract data type](https://en.wikipedia.org/wiki/Abstract_data_type)"(ADT) which has the following two methods:<br />
Note that the length of a stamp must be truncated to a maximal size, because the system has to work under AIKR.<br />
Note also that one field of the ADT is the content of the stamp, it is typically stored as a array.<br />
<br />
**create(content) -> Stamp** // creates a new stamp based on a initial stamp content<br />
Returns the truncated content as a new Stamp<br />
<br />
**merge(a, b) -> Stamp** // merges two stamps into a new one<br />
It has to interleave the content of a and b by "zipping" a and b together. Zipping here refers to the [zip](https://stackoverflow.com/questions/1115563/what-is-zip-functional-programming) function in functional languages, the result of this zip has to be flattened from an array of tuples to an array of items.<br />
The result of the zip has to be truncated, because the system has to work under AIKR.<br />
<br />
ex1:<br />
a1 a2 a3 a4<br />
b1 b2 b3 b4<br />
results in the array for the stamp:<br />
a1 b1 a2 b2 a3 b3 a4 b4<br />
<br />
ex2:<br />
a1 a2 a3<br />
b1 b2 b3 b4 b5 b6 b7<br />
results in the array for the stamp:<br />
a1 b1 a2 b2 a3 b3 b4 b5 b6 b7<br />
<br />
**checkOverlap(a, b) -> bool** // checks if two stamps overlap<br />
An implementation has to check if items in a appear in b or vice versa.<br />

# resource considerations
This chapter discusses some ways to trade between space and time requirements of the discussed methods.
Note here that an implementation may choose to trade space and time dynamically.
It could for example compress a stamp that isn't used a lot for computations with checkOverlap() and merge() with gzip to save space for the stamp. An implementation may decide to undo this tradeoff if the stamp is used more often at which point decompression on the fly for checkOverlap() takes to much time.<br />
<br />
Note also that all known implementations do only accelerate the checkOverlap() with hashes and other tricks. They do not try to compress the stamp on demand.

## checkOverlap(a, b)
Note here that an implementation may choose any method to accelerate the check with for example a hash lookup etc. One other way to speedup the check is to iterate over the smallest stamp and check for the existence of the items in the larger stamp.
