# gmt_Parameter

Defines a model parameter that is not a state variable, or control input. These parameters are typically sizing or physical properties within the model such as volumes, heat transfer coefficients, specific heat, etc. The class has three required inputs with two optional inputs. The first input is a description of the model parameter written as a string. The second input is the variable defined in the model. The variable defined in the model can be either an expression or scalar variable. The third input is the data associated with the variable. Scalar parameters enter the scalar value for model whereas lookup tables will enter data as a structure where each structure field corresponds to the lookup field variable names. The optimization option is used to make a variable an input into the ODE/DAE for optimization. The common option is used to make a variable common throughout a system model in the case of fluid properties or other physical properties that are shared within system model. 

## Constructor

```matlab
obj = gmt_Parameter(Description, Variable, Data)
obj = gmt_Parameter(..., "Units", "Pa", "Optimization", true, "Common", true)
```

## Parameter Types

Type is detected automatically from the `Variable` string.

| `Variable` contains | Type | Notes |
|--------------------|------|-------|
| `"interp"` | `Lookup` | Model becomes `Numerical` |
| `"net"` | `Neural_Network` | Model becomes `Numerical` |
| `"="` | `Scalar` (Expression) | Derived quantity, e.g. `"A = pi*r^2"` |
| anything else | `Scalar` | Simple numeric constant |

```matlab
% Scalar
P1 = gmt_Parameter("Capacitance",  "C",   1e-6, "Units", "m^3/Pa");

% Optimization variable
P2 = gmt_Parameter("Valve gain",   "Kv",  0.25, "Optimization", true);

% Shared system-level constant
P3 = gmt_Parameter("Gas constant", "R",   287,  "Common", true);

% Expression
P4 = gmt_Parameter("Area",         "A = pi*r^2", []);

% 1-D lookup table
data.x = [0,1,2]; data.y = [0,0.5,1.0];
P5 = gmt_Parameter("Flow map", "interp1(x,y,u)", data);
```

## Key Properties

| Property | Description |
|----------|-------------|
| `ParameterType` | `Scalar`, `Lookup`, or `Neural_Network` |
| `Expression` | `true` if `Variable` contains `"="` |
| `Optimization` | Preserved as free variable during parameter substitution |
| `Common` | Assigned to system-level parent when combining components |

## gmt_ParameterType & gmt_ModelType Enumerations

```matlab
gmt_ParameterType.Scalar          % simple constant or expression
gmt_ParameterType.Lookup          % interp1/2/3 table
gmt_ParameterType.Neural_Network  % net(u)

gmt_ModelType.Analytical   % all parameters are Scalar — symbolic ops available
gmt_ModelType.Numerical    % contains Lookup or Neural_Network
```

## See Also
[gmt_Graph](gmt_Graph) | [gmt_Vertex](gmt_Vertex) | [gmt_Edge](gmt_Edge)
