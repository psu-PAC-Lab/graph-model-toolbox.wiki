# gmt_Graph

This is the core class of the toolbox with the main function of creating a graph-based model objects that later can be analyzed, and simulated. All component models and system models are derived from the `gmt_Class`. The class has 7 inputs arguments to create a graph-based model. The first input argument is a description of the model. The second input argument is the edge matrix, where each row corresponds to an edge in the model, the first column corresponds to the tail vertex number, and second column corresponds to the head vertex number. The third input argument is an array of edge objects that define each edge in the model, where each index corresponds to the edge number. The fourth input argument is an array of vertex objects that define each vertex in the model, where each index corresponds to the vertex number. The fifth input argument is an array of parameter objects that define each model parameter in the model. The sixth input argument is an array of input objects that define each input into the model. Lastly, the seventh input argument is an array of port objects that correspond to each port in the model.

Core superclass that assembles a directed graph model and provides methods for analysis, simulation, and visualization. See [Core Concepts](Core-Concepts) for the underlying theory and [Tutorial](Tutorial) for worked examples.

## Constructor

```matlab
obj = gmt_Graph(Name, EdgeMatrix, Edges, Vertices, Parameters, Inputs, Ports)
obj = gmt_Graph(..., "InitCon", x0, "BuildSim", filepath, "SystemModel", true)
```

`EdgeMatrix` is `Ne × 2` where each row is `[tailVertex, headVertex]`.

## Key Properties

| Property | Description |
|----------|-------------|
| `Name` | Model name |
| `EdgeMatrix` | Edge connectivity matrix |
| `Edges` / `Vertices` | Arrays of `gmt_Edge` / `gmt_Vertex` objects |
| `States` | State variable names (`x1`, `x2`, ...) |
| `Inputs` | Input variable names (`u1`, `u2`, ...) |
| `Disturbances` | External algebraic variable names |
| `ModelParameters` | Active `gmt_Parameter` objects |
| `SystemEquations` | Symbolic equations; access via `.Expression` |
| `SystemEquationsSubs` | Equations after parameter substitution; access via `.Expression` |
| `InitialConditions` | Initial state values |
| `Ports` | `gmt_Port` objects for component connections |

## Methods

### Model Reports
| Method | Description |
|--------|-------------|
| `gmt_ReportGraph()` | Print vertex and edge tables |
| `gmt_ReportParameter()` | Print parameter table |
| `gmt_ReportInput()` | Print input table |
| `gmt_ReportInitCon()` | Print initial conditions |
| `gmt_ReportConnection()` | Print port connection table |
| `gmt_ReportFull()` | Print all of the above |

### Analysis & Simulation
| Method | Description |
|--------|-------------|
| `gmt_ControlModel()` | Linearize model; returns `[A, B, Z]`. Options: `"Simplify"`, `"NumSub"`, `"Discrete"` (sample time) |
| `gmt_InitCon(x0)` | Set initial conditions |
| `gmt_BuildSim(filepath)` | Write ODE function, run script, and `.mat` file to disk |

### Model Parameter Modification
| Method | Description | Input Column 1|  Input Column 2|
|--------|--------------|--------------|--------------|
| `gmt_ParamVals(N×2)` | Update scalar parameter values | Variable name as string | Value as numeric |
| `gmt_ParamCommon(N×2)` | Replaces old model parameter variable with new variable| Old variable name as string | New variable name as string | 
| `gmt_ParamOpt(N×2)` | Set parameter optimization flags | Variable name as string | Enable/disable optimization parameter as logical|

### Visualization
| Method | Description |
|--------|-------------|
| `gmt_PlotGraph()` | Interactive plot. Pass `'SimplifyLabels', true` for dense graphs. |

### System Model Creation

| Method | Description |
|--------|-------------|
| `gmt_Graph.gmt_Combine(Name, {PrimaryList, SecondaryList}, PortArray)` | Static method to combine component models into system models |

Each row of `PrimaryList`/`SecondaryList` defines one port connection. `PortArray` is `N × 2` with port indices `[primary_port, secondary_port]`. The primary object's equation takes precedence at each merge point.

> Input dependencies between components are **not** resolved automatically — use `gmt_InputCommon` after combining.

See [Tutorial](Tutorial#part-2-multi-component-system-model) for a full example.

### Input Commonization

| Method | Description | Input Column 1|  Input Column 2|
|--------|--------------|--------------|--------------|
| `gmt_InputCommon(N×2 string)` | Replace inputs with common expressions (required after `gmt_Combine` to define flow dependencies) | Old input variable as string | New input variable as string, can be an expression of multiple inputs |

## See Also
[gmt_Vertex](gmt_Vertex) | [gmt_Edge](gmt_Edge) | [gmt_Parameter](gmt_Parameter) | [gmt_Input](gmt_Input) | [gmt_Port](gmt_Port)
