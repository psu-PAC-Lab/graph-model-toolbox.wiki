This tutorial follows the `gmtTutorial.mlx` MATLAB Live Script included with the toolbox. It covers two workflows:

1. [Single-component model](#part-1-single-component-model) — using a pre-built `gmt_Tank` component
2. [Multi-component system model](#part-2-multi-component-system-model) — combining tanks, heat loads, and junctions into a fuel system

---

## Part 1: Single-Component Model

### Creating a Component

```matlab
close all; clear all; clc

MainTank = gmt_Tank("MainTank")
```

This creates a `gmt_Tank` object with default parameters. It is a subclass of `gmt_Graph` and inherits all graph-model methods.

### Inspecting the Model

```matlab
MainTank.gmt_ReportInitCon   % state variables and current initial conditions
MainTank.gmt_ReportFull      % all tables: vertices, edges, parameters, inputs, ports
MainTank.gmt_PlotGraph       % interactive directed graph plot
```

### Setting Initial Conditions

```matlab
% After creation
MainTank = MainTank.gmt_InitCon([300, 6000])

% At creation time
MainTank = gmt_Tank("MainTank", "InitCon", [300, 6000])
```

The vector length must match the number of internal states shown by `gmt_ReportInitCon`.

### Generating Simulation Files

```matlab
pathName = "C:\path\to\output\folder";
MainTank = gmt_Tank("MainTank", "InitCon", [300, 6000], "BuildSim", pathName)
```

This writes three files to `pathName`:

| File | Description |
|------|-------------|
| `sysFun_MainTank.m` | ODE function: `xdot = f(t, x, u)` |
| `sysFun_MainTankSimScript.m` | Ready-to-run simulation script |
| `sysObj_MainTank.mat` | Saved model object |

The ODE function can be passed directly to `ode45`, `ode23s`, or `ode15s`.

### Model Linearization

`gmt_ControlModel` returns state matrix `A`, input matrix `B`, and affine offset `Z` via first-order Taylor expansion:

$$\dot{x} \approx Ax + Bu + Z$$

`Z` provides a linear approximation of the full nonlinear dynamics without requiring deviation variables from a trim point.

```matlab
[A, B, Z] = MainTank.gmt_ControlModel                      % symbolic
[A, B, Z] = MainTank.gmt_ControlModel("Simplify", true)    % simplified
[A, B, Z] = MainTank.gmt_ControlModel("NumSub", true)      % numerical
```

### Inspecting System Equations

```matlab
MainTank.SystemEquations.Expression       % symbolic (before parameter substitution)
MainTank.SystemEquationsSubs.Expression   % after parameter substitution
```

---

## Part 2: Multi-Component System Model

This section builds a fuel system based on the dual-tank architecture from:

> D. B. Doman, "Fuel flow control for extending aircraft thermal endurance part I: underlying principles," *AIAA SciTech 2016 Forum*, San Diego, CA, Jan. 2016.

### Defining Components

```matlab
HeatLoad    = gmt_HeatLoad("HeatLoad");
CoolerLoad  = gmt_HeatLoad("CoolerLoad");
MainTank    = gmt_Tank("MainTank");
RecirTank   = gmt_Tank("RecirTank");
EngineSplit = gmt_SplitJunction("EngineSplit", 1, 2);
TankSplit   = gmt_SplitJunction("TankSplit", 2, 1);
```

### Defining the Connection Structure

System models are created by connecting component models together, which requires defining primary object, `PrimaryObj`, secondary object, `SecondaryObj`, and port arrays, `PortArray`. The primary object, `PrimaryObj`, secondary object, `SecondaryObj`arrays are concatenated together using a cell array denoted by `{}` to create an object array, `ObjectArray`, that is used to construct system model. The port array is used to define the connection point in each component model. 

**Note: System equations are inherited from primary objects, e.g. in an edge connection the edge equation from the primary object is used in the system model.**

```matlab
PrimaryObj = ...
    {MainTank; RecirTank; RecirTank; CoolerLoad; EngineSplit; HeatLoad};

SecondaryObj = ...
    {TankSplit; TankSplit; CoolerLoad; EngineSplit; HeatLoad; TankSplit};

ObjectArray = {PrimaryObj, SecondaryObj};

% [primary_port, secondary_port]
PortArray = ...
    [2, 1;
     2, 2;
     1, 2;
     1, 2;
     1, 2;
     1, 3];
```

### Combining into a System Model

A system model is created by passing the `ObjectArray` and `PortArray` created above to the `gmt_Combine` method within the `gmt_Graph` class. The output of the expression must be assigned a variable name to the workspace, in this case the object is assigned to `FuelSystem`. The toolbox will connect the component models together then update the associated model data including edges, vertices, inputs, parameters, and ports. 

```matlab
FuelSystem = gmt_Graph.gmt_Combine("FuelSystem", ObjectArray, PortArray);
```
### Matching Dependent Inputs

Input dependencies are **not** resolved automatically and require post processing by the user. A string array variable `InputMatching` defines the mapping between old and new variables. The relationships can be algebraic as well as variable replacement. The first column of string array is the old variable and the second column of string is the new variable or expression. The `gmt_InputCommon` method called from the system object `FuelSystem` to update the system model input variables. The output of this expression must be assigned to object name in the workspace, in this example the output is assigned to original system model object name `FuelSystem`. 

```matlab
InputMatching = ...
    ["u2", "(u7+u9)";
     "u5", "(u7+u9)";
     "u1", "u8";
     "u4", "(u7+u9-u8)"];

FuelSystem = FuelSystem.gmt_InputCommon(InputMatching)
```

### Reports and Initial Conditions

Initial conditions can be added to component or system models after the object is instantiated to the workspace. In the `FuelSystem` object, there are 8 dynamic state variables that require initial conditions. All initial conditions must entered in a row vector form. Initial conditions are added by calling the `gmt_InitCon` method from the system model object `FuelSystem` then assigning the output to the same system object name `FuelSystem`.

```matlab
FuelSystem = FuelSystem.gmt_InitCon([300, 300, 300, 300, 6000, 300, 1500, 300])
```

### Simulation

Simulation files can generated after the object is instantiated to the workspace by calling the `gmt_BuildSim` method from the system object name `FuelSystem`. The output must be reassigned to the same system object name `FuelSystem` in the workspace. The input argument `pathName` is a string data type that defines the file path location for simulation files. 

```matlab
FuelSystem = FuelSystem.gmt_BuildSim(pathName)
```

### Linearization

Models can be linearized using a first order Taylor series approximation by calling the `gmt_ControlModel` method from the system object name `FuelSystem`. The function will return a symbolic expression for the A matrix, B vector, and affine Z vector. The Z vector represents that affine term about the linearization point. The option input argument `NumSub` will replace parameters variables with this numerical substitute. 

```matlab
[As, Bs, Zs] = FuelSystem.gmt_ControlModel("NumSub", true)
```

---

## See Also

[Core Concepts](Core-Concepts) | [Component Library](Component-Models) | [Creating Systems](Creating-Systems) | [Simulating Systems](Simulating-Systems)
