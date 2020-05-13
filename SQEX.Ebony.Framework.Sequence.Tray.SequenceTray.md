* Subclass of: [SQEX.Ebony.Framework.Sequence.Tray.SequenceTrayBase](https://github.com/youarebritish/Luminaire/wiki/SQEX.Ebony.Framework.Sequence.Tray.SequenceTrayBase)
* Examples
  * level/levelresource/templatetray/common/get_nearest_actor.ebex

A nested sequence. Its usage of refInPorts_, refOutPorts_, triInPorts_, and triOutPorts_is strange since it seems to connect input pins to other input pins. Perhaps this is a kind of dummy node and this is a way of indicating what the "real" input pins are to the underlying sequence?