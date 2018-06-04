To comment, approve, reject, discuss... existing mappings and mapping annotations, the [Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) and [Web Annotation Protocol](https://www.w3.org/TR/annotation-protocol/) should be used. Each annotation...

* has a unique `id` (IRI).
* can have a body (comment, tag, question...).
* has a target (the annotation) as IRI. In addition the linked mapping can be included for convenience. It would also be  possible to refer to a part of the mapping but this is less required and more complex.
* can have metadata (date, creator...).

**Crucial question**: what is the IRI of a mapping to refer to?

* mint new IRIs for each new mapping
* derive IRIs from mapping content (so "same" mapping (recommendations) from different sources get same IRI and can only be annotated as one) 