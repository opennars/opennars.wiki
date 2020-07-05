The deriver consumes one premise or two premises, which are sentences, and computes conclusions with functions. These functions implement the derivation rules of NAL.

A implementation has to filter the applicable rules by matching the premises to the premises of each rule.

Ex:
> premises: <Y --> XX>. <XX --> d>.
> rule: <A --> B>. <B --> C>. |- <A --> C>.
>   (rule matches, A is assigned with Y, B with XX and C with d)
> rule: <A --> B>. <C --> B>. |- <A <-> C>.
>   (rule doesn't match)

A implementation of a deriver may employ a [trie](https://en.wikipedia.org/wiki/Trie) to accelerate the lookup. Examples for this are the implementation in Narjure or ALANN2018.

