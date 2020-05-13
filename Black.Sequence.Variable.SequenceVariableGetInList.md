* Subclass of: [SQEX.Ebony.Framework.Sequence.SequenceAction](https://github.com/youarebritish/Luminaire/wiki/SQEX.Ebony.Framework.Sequence.SequenceAction)
* Examples
  * level/levelresource/templatetray/common/get_nearest_actor.ebex
* Properties
  * list_: The list variable to query
  * nodeIndex_: The index variable
  * getIndex: If the index variable is invalid, use this index instead.
  * element_: The retrieved element
  * success_: Node to activate if an element was found
  * failure_: Node to activate if no element was found

On activate, returns an element in a list.
