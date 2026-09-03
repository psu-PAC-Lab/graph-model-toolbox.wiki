# gmt_Input

Defines a control input variable into a model. The class has a minimum of two input arguments. The first input argument 'VariableName' defines the variable used in the edge and vertex equations. [Note: The variable must match the variable defined in the edge and vertex equations exactly]. The second input argument is a description of control input for readability. There is an optional third input argument that defines the units associated with control input. 

## Constructor

```matlab
obj = gmt_Input(VariableName, Description)
obj = gmt_Input(VariableName, Description, "Units", "kg/s")
```

```matlab
U1 = gmt_Input("u",  "Supply pressure",      "Units", "Pa");
U2 = gmt_Input("u1", "Inlet mass flow rate", "Units", "kg/s");
U3 = gmt_Input("u2", "Outlet mass flow rate","Units", "kg/s");
```

## Key Properties

| Property | Description |
|----------|-------------|
| `VariableName` | Variable name used in equation |
| `Description` | Control input description |
| `Units` | Optional - Engineering units  |
| `GraphVariableName` | Auto-filled based on graph model data |
| `Parent` | Auto-filled based on parent graph object name |

## Notes

- When components are combined via `gmt_Graph.gmt_Combine`, input variables are renumbered based on the total number of inputs into the combine system model. Use `gmt_ReportInput` to see the renamed variables, then `gmt_InputCommon` to define any algebraic dependencies.

## See Also
[gmt_Graph](gmt_Graph) | [gmt_Edge](gmt_Edge)
