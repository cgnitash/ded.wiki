**Work in Progress**

Encoding is not implemented as a core concept yet, at least in a way that's exposed to component authors.

This is definitely planned. Currently, the only available Encoding component is called `$encoding`, and is a linear sequence of bytes with an assortment of mutational operators.

* pointMutate 

Individual sites can be mutated

* copyChunk 

Chunks of sites can be copied to other locations

* delChunk 

Chunks of sites can be deleted from various locations

* etc.
