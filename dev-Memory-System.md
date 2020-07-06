A Memory-System here refers to a _conceptual_ component of an implementation that 
manages a set of concepts which are addressed by a name, which is a term. It has to limit the number of concepts to a fixed maximal amount to keep the system under AIKR. See also [here](Memory-Overview) for a more detailed discussion.

The memory system can be implemented with a "[abstract data type](https://en.wikipedia.org/wiki/Abstract_data_type)"(ADT) which has the methods listed on this page.

Note that the method queryByTerm() can be implemented with versions which only consider temporal sentences (with a predictive implication etc.) by subject or predicate.

# Requirements
* memory need must stay under bounded max size (because of AIKR)
* query must be answered with max time (because of AIKR)
* lookup should be O(1) or O(n log n), because a short working cycle is favorable over a larger one

## queryByTerm(term) -> Concept
Returns the concept by name of the concept. Can return no result if no concept is named by the term.
## conceptualize(sentence)
Iterates over all (eligable) sub-terms of the sentence. It creates a new concept by name of the term if the term doesn't name a concept. The last step of this method is to put the sentence into all Concepts which are named by sub-terms.

Example: TODO
