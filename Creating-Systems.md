System model are created by combining two or more component models together using `gmt_Combine` method from the `gmt_Graph` method. Component models are connected together at port connections defined by user. After a system model is created input dependencies can also be defined by the user using the `gmt_InputCommon` method. 

## Step 1 — Define Components

Each component must have ports defined at construction.

```matlab
MainTank    = gmt_Tank("MainTank");
RecirTank   = gmt_Tank("RecirTank");
HeatLoad    = gmt_HeatLoad("HeatLoad");
CoolerLoad  = gmt_HeatLoad("CoolerLoad");
EngineSplit = gmt_SplitJunction("EngineSplit", 1, 2);
TankSplit   = gmt_SplitJunction("TankSplit",   2, 1);
```

## Step 2 — Define Connections

System models are created by connecting component models together, which requires defining primary object, `PrimaryObj`, secondary object, `SecondaryObj`, and port arrays, `PortArray`. The primary object, `PrimaryObj`, secondary object, `SecondaryObj`arrays are concatenated together using a cell array denoted by `{}` to create an object array, `ObjectArray`, that is used to construct system model. The port array is used to define the connection point in each component model. 

**Note: System equations are inherited from primary objects, e.g. in an edge connection the edge equation from the primary object is used in the system model.**

```matlab
PrimaryObj = {MainTank; RecirTank; RecirTank; CoolerLoad; EngineSplit; HeatLoad};
SecondaryObj = {TankSplit; TankSplit; CoolerLoad; EngineSplit; HeatLoad; TankSplit};

ObjectArray = {PrimaryObj, SecondaryObj};

% [primary_port, secondary_port] for each connection
PortArray = [2, 1;
             2, 2;
             1, 2;
             1, 2;
             1, 2;
             1, 3];
```

## Step 3 — Combine

A system model is created by passing the `ObjectArray` and `PortArray` created above to the `gmt_Combine` method within the `gmt_Graph` class. The output of the expression must be assigned a variable name to the workspace, in this case the object is assigned to `FuelSystem`. The toolbox will connect the component models together then update the associated model data including edges, vertices, inputs, parameters, and ports. 

```matlab
FuelSystem = gmt_Graph.gmt_Combine("FuelSystem", ObjectArray, PortArray);
```
## Step 4 — Match Dependent Inputs

Input dependencies are **not** resolved automatically and require post processing by the user. A string array variable `InputMatching` defines the mapping between old and new variables. The relationships can be algebraic as well as variable replacement. The first column of string array is the old variable and the second column of string is the new variable or expression. The `gmt_InputCommon` method called from the system object `FuelSystem` to update the system model input variables. The output of this expression must be assigned to object name in the workspace, in this example the output is assigned to original system model object name `FuelSystem`. 

```matlab
InputMatching = ["u2", "(u7+u9)";
                 "u5", "(u7+u9)";
                 "u1", "u8";
                 "u4", "(u7+u9-u8)"];

FuelSystem = FuelSystem.gmt_InputCommon(InputMatching);
```

## Step 5 — Inspect and Set Initial Conditions

Initial conditions can be added to component or system models after the object is instantiated to the workspace. In the `FuelSystem` object, there are 8 dynamic state variables that require initial conditions. All initial conditions must entered in a row vector form. Initial conditions are added by calling the `gmt_InitCon` method from the system model object `FuelSystem` then assigning the output to the same system object name `FuelSystem`. The `gmt_ReportInitCon` can be called from the system model object `FuelSystem` to understand the required initial conditions that must be assigned and associated units.

```matlab
FuelSystem.gmt_ReportInitCon
FuelSystem = FuelSystem.gmt_InitCon([300, 300, 300, 300, 6000, 300, 1500, 300]);
```

## Port Connection Rules

- Ports are defined on each component with `gmt_Port(PortType, ElementNumber, EnergyDomain)`.
- Paired ports must share the same `EnergyDomain`.
- `EdgeConnection` ports merge at a shared edge; `VertexConnection` ports merge at a shared vertex node.

See [gmt_Port](gmt_Port) for the full port reference and [Tutorial](Tutorial#part-2-multi-component-system-model) for the complete fuel system walkthrough.

## See Also
[gmt_Graph](gmt_Graph) | [gmt_Port](gmt_Port) | [Component Library](Component-Library) | [Simulating Systems](Simulating-Systems)
