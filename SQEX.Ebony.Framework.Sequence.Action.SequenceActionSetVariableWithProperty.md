* Subclass of: [SQEX.Ebony.Framework.Sequence.SequenceAction](https://github.com/youarebritish/Luminaire/wiki/SQEX.Ebony.Framework.Sequence.SequenceAction)
* Examples
  * level/levelresource/templatetray/common/get_nearest_actor.ebex
* Properties
  * varGet_: The variable whose value to get.
  * varSet_: The variable into which to write the value.
  * type_: The type of value to get.
  * boolValue_: Default boolean value to return if varSet_ is invalid.
  * intValue_: Default int value to return if varSet_ is invalid.
  * floatValue_: Default float value to return if varSet_ is invalid.
  * vectorValue_: Default vector value to return if varSet_ is invalid.
  * stringValue_: Default string value to return if varSet_ is invalid.
  * fixidValue_: Default fixid value to return if varSet_ is invalid.
  * isRandom_: If the type is int or float, return a random value within a range.
  * randomMin_: If isRandom_, minimum value of the range.
  * randomMax_: If isRandom_, maximum value of the range.

On activate, get a variable's value and write it to another variable.