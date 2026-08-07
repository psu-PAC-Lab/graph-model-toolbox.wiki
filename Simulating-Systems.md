Systems can be simulated from the command line using an ODE solver or in Simulink. GMT has built-in automation to generate the necessary files to quickly simulate a model from the command with minimal user defined information. Command line simulations offer improved computational performance over Simulink due to reduced computational overhead.  

## Command Line Simulations

### Step 1 — Set Initial Conditions

Use `gmt_ReportInitCon` to see the state variables in order, then assign a value for each:

```matlab
model.gmt_ReportInitCon

model = model.gmt_InitCon([101325, 293.15]);  % one value per state, in listed order
```

Initial conditions can also be set at construction time:

```matlab
model = gmt_model("model", "InitCon", [101325, 293.15]);
```

### Step 2 Option A — Generate Simulation Files After Initiation

Simulation files can be generated after initiation using the following command. The `gmt_BuildSim` method requires a single input argument that defines the file path to save simulation files. `gmt_BuildSim` writes three files to the specified folder. 

```matlab
model = model.gmt_BuildSim("./generated/my_model");
```

### Step 2 Option B — Generate Simulation Files During Initiation

Alternatively, simulation files can be generated during initiation using the following command by passing the optional input argument `"BuildSim"` along with the file path to the constructor.

```matlab
model = gmt_Model("model", "InitCon", [101325, 293.15]), "BuildSim", "./generated/my_model");
```

| File | Description |
|------|-------------|
| `sysFun_model.m` | ODE function: `xdot = f(t, x, u)` |
| `sysFun_modelSimScript.m` | Simulation script (calls the solver) |
| `sysObj_model.mat` | Saved graph model object |

### Step 3 — Run the Simulation

Open `sysFun_modelSimScript.m` then define boundary conditions, disturbances, and inputs, or call the ODE function directly with any MATLAB solver:

```matlab
u = @(t) [0.5];                          % input function (mass flow, kg/s)
f = @(t, x) my_model_fun(t, x, u(t));   % wrap ODE function

[t, x] = ode45(f, [0, 100], model.InitialConditions);

plot(t, x)
```

For stiff systems (common in thermal and hydraulic models), use `ode15s` or `ode23s` instead of `ode45`.

## Simulink Simulations

## See Also
[gmt_Graph](gmt_Graph) | [Model Interaction](Model-Interaction) | [Creating Systems](Creating-Systems)
