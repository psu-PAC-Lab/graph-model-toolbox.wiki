# gmt_Edge

Defines the flow equation for a directed graph edge. The class requires two input arguments with an optional 3rd input argument. The first input argument describes the edge using a string data type. The second input argument defines the power flow equation in terms of the headstate `xh`, tailstate `xt`, control input `u`, and model parameters. As a best practice, the input variables should be number starting from one in each component model, example `u1`, `u2`, `u3`, etc. Model parameter variables used in the edge equation must have a corresponding model parameter object in the component. Model parameters are values that may need to be reconfigured based on component sizing or physical property changes. Model parameters that are fixed constant can use the numerical value directly in the edge equation example: `pi = 3.14`. The optional 3rd input argument defines whether the edge is external to the model. By default all edges are considered to be internal into the model.

## Constructor

```matlab
obj = gmt_Edge(EdgeName, EdgeEq)
obj = gmt_Edge(EdgeName, EdgeEq, "External", true)
```

## Equation Syntax

| Symbol | Meaning |
|--------|---------|
| `xh` | Head vertex state(s) |
| `xt` | Tail vertex state(s) |
| `u1`, `u2` | Input variables |

Indices must start at 1 and be sequential. Single and indexed notation cannot be mixed.

```matlab
E1 = gmt_Edge("Orifice",       "Cd*A*sqrt(xh - xt)");
E2 = gmt_Edge("Pipe",          "(xh - xt)/R");
E3 = gmt_Edge("Control Valve", "Kv*u*(xh - xt)", "External", true);
E4 = gmt_Edge("Flow Source",   "u",               "External", true);
```

## Key Auto-Generated Properties

| Property | Description |
|----------|-------------|
| `EdgeType` | `Internal` (default) or `External` |
| `HeadStateVariables` / `TailStateVariables` | Detected state variables |
| `InputVariables` | Detected input variables |
| `NeHS` / `NeTS` / `NeU` | Number of head states / tail states / inputs |

## gmt_EdgeType Enumeration

```matlab
gmt_EdgeType.Internal   % flow computed from vertex states (default)
gmt_EdgeType.External   % flow driven by a user-supplied input u
```

## See Also
[gmt_Graph](gmt_Graph) | [gmt_Vertex](gmt_Vertex) | [Core Concepts](Core-Concepts)