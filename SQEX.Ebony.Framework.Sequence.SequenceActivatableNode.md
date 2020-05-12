* Subclass of: [SQEX.Ebony.Framework.Sequence.SequenceNode](https://github.com/youarebritish/Luminaire/wiki/SQEX.Ebony.Framework.Sequence.SequenceNode)

Base class for nodes which can be activated.

Has two properties: triInPorts_ and triOutPorts_; the 'tri' is probably short for 'trigger.' Although these properties are arrays of SQEX.Ebony.Framework.Node.GraphPin, it seems only SQEX.Ebony.Framework.Node.GraphTriggerInputPin and SQEX.Ebony.Framework.Node.GraphTriggerOutputPin are used. Verify this.