* Subclass of: SQEX.Ebony.Framework.Node.GraphNode

Base class for sequence nodes. Its refInPorts_ and refOutPorts_ properties are used to connect it to other nodes.

Has two properties: refInPorts_ and refOutPorts_. Although these properties are arrays of SQEX.Ebony.Framework.Node.GraphPin, it seems only SQEX.Ebony.Framework.Node.GraphVariableInputPin and SQEX.Ebony.Framework.Node.GraphVariableOutputPin are used. Verify this.