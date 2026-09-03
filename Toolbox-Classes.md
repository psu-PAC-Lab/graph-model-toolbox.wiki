Reference index for all classes in the gmt Toolbox.

## Core Classes

| Class | Role |
|-------|------|
| [gmt_Graph](gmt_Graph) | Defines graph model structure. Superclass for all component models. |
| [gmt_Vertex](gmt_Vertex) | Defines vertex state dynamics via a capacitance equation. |
| [gmt_Edge](gmt_Edge) | Defines power flow equation for a directed edge. |
| [gmt_Parameter](gmt_Parameter) | Defines model parameter and associated numerical data|
| [gmt_Input](gmt_Input) | Defines model control input and associated metadata|
| [gmt_Port](gmt_Port) | Defines port for connecting component models into system models. |

## Enumerations

Each enumeration is documented on the page of the class that uses it.

| Enumeration | Values | Reference |
|-------------|--------|---------------|
| `gmt_EdgeType` | `Internal`, `External`, `Unassigned` | [gmt_Edge](gmt_Edge) |
| `gmt_VertexType` | `Internal`, `External`, `Unassigned` | [gmt_Vertex](gmt_Vertex) |
| `gmt_StateType` | `Dynamic`, `Algebraic` | [gmt_Vertex](gmt_Vertex) |
| `gmt_ParameterType` | `Scalar`, `Lookup`, `Neural_Network` | [gmt_Parameter](gmt_Parameter) |
| `gmt_ModelType` | `Analytical`, `Numerical` | [gmt_Parameter](gmt_Parameter) |
| `gmt_PortType` | `EdgeConnection`, `VertexConnection` | [gmt_Port](gmt_Port) |
| `gmt_EnergyDomain` | `Hydraulic`, `Electrical`, `Thermal`, `Mechanical`, `Chemical`, `Voltage`, `Current`, `Unassigned` | [gmt_Port](gmt_Port) |
