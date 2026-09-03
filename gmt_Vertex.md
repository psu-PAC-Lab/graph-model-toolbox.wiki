# gmt_Vertex

Defines the state dynamics of a graph vertex via a vertex equation. The class requires two input argument with two optional input arguments. The first input argument is name of the vertex expressed as a string data type. The second input argument is the vertex equation expressed as a string data type. The vertex equation defines if the vertex is dynamic by using the syntax `x_dot` or algebraic by using the syntax `x`. The remaining terms in the expression define the capacitance of the vertex and are automatically parsed from the expression. The first optional input argument defines it the vertex is external to the model in the case of sink and source vertices. The second optional input argument defines the units associated with the state variable , which in the dynamic case is the integration of the state derivative `x_dot` or in the algebraic case is directly the units of `x`. 

## Constructor

```matlab
obj = gmt_Vertex(VertexName, CapacitanceEquation)
obj = gmt_Vertex(..., "External", true, "Units", "Pa")
```

## Equation Syntax

| Symbol | Meaning |
|--------|---------|
| `x_dot` | Dynamic Vertex |
| `x` | Algebraic Vertex |
| `u1`, `u2` | Input variables |

Single and indexed notation cannot be mixed in the same equation.

**Dynamic vertex** (contains `_dot`):
```matlab
V = gmt_Vertex("Pressure Node", "C*x_dot", "Units", "Pa");
V = gmt_Vertex("Thermal Mass",  "m*Cp*x_dot", "Units", "K");
```

**Algebraic vertex** (boundary condition, no `_dot`):
```matlab
V = gmt_Vertex("Supply Pressure", "u", "External", true, "Units", "Pa");
```

## Key Auto-Generated Properties

| Property | Description |
|----------|-------------|
| `StateType` | `Dynamic` or `Algebraic` |
| `StateVariables` | Independent state variable names |
| `StateDerVariables` | Derivative variable names |
| `Capacitance` | Extracted capacitance term |
| `VertexType` | `Internal` (default) or `External` |
| `NvS` / `NvU` | Number of states / inputs |

## gmt_VertexType Enumeration

```matlab
gmt_VertexType.Internal   % contributes to system states (default)
gmt_VertexType.External   % boundary condition or source
```

## gmt_StateType Enumeration

```matlab
gmt_StateType.Dynamic     % capacitance equation contains _dot
gmt_StateType.Algebraic   % no derivative term
```

## See Also
[gmt_Graph](gmt_Graph) | [gmt_Edge](gmt_Edge) | [Core Concepts](Core-Concepts)
[gmt_Graph](gmt_Graph) | [gmt_Edge](gmt_Edge)
