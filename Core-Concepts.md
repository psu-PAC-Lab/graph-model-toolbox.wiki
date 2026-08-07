# Core Concepts

## The Graph Model Formulation

The gmt Toolbox represents physical systems using **directed graphs**. A directed graph $G = (V, E)$ consists of:

- A set of **vertices** $V$ — representing energy-storing elements
- A set of **directed edges** $E$ — representing power flows between energy storage elements

---

## Vertices

A vertex represents an energy storage storage, which can be defined dynamically or algebraically, the behavior is mathematically defined using the vertex equation.

### Dynamic Vertices

A **dynamic** vertex is when the vertex equation contains the time derivative, which is defined by using `_dot` suffix on the state variable `x`. The example below is from the heat exchanger model. 

```matlab
V(1) = gmt_Vertex("Temperature - Fluid A","cp_f_a*V_a*rho_f_a*x_dot", "Units", "K");

% where 
% cp_f_a: fluid specific heat - fluid a, units: (J/(kg*K))
% V_a: control volume - fluid a, units (m^3)  
% rho_f_a: fluid density - fluid a, units (kg/m^3)
```

### Algebraic Vertices

A **algebraic** vertex is when the vertex equation does not contains the time derivative, which is defined by only using the state variable `x`. The example below is from the heat exchanger model. 

```matlab
V(1) = gmt_Vertex("Source Temperature - Fluid A","x","External",true,"units","K");
```

### Internal vs External

A vertex can either be **internal** or **external**. The table below outlines the difference between internal and external vertices.

| Type | Definition|
|------|---------|
| `Internal` | Computed internally based on system dynamics |
| `External` | Defined externally acting as boundary condition or disturbance |

---

## Edges

An edge represents a power flow between two vertices, described by a **power flow equation** that may depend on head/tail vertex states, inputs, and parameters.

### Head and Tail Notation

| Symbol | Meaning |
|--------|---------|
| `xh` | Head vertex state |
| `xt` | Tail vertex state |

Below is an example of defining edge for the heat exchanger model. 

```matlab
E(1) = gmt_Edge("Inlet Heat Advection - Fluid A","cp_f_a*u1*xt");
E(2) = gmt_Edge("Wall Conduction - Fluid A","h_a*A_a*(xt-xh)");
```

### Internal vs External



| Type | Meaning |
|------|---------|
| `Internal` | Computed internally based on system dynamics |
| `External` | Defined externally acting as boundary condition or disturbance |

---

## Edge Matrix

The edge matrix defines how the vertices and edges are connected together. Each row of the edge matrix corresponds to an edge, the first column of the edge matrix defines the tail vertex index, and the second column of the edge matrix defines the head vertex index. Edges and vertices are all indexed starting from 1. A power flow is considered positive when starting from tail vertex to head vertex.

```
EdgeMatrix(i, :) = [tail_vertex_index, head_vertex_index]
```

## System Equation Assembly

During `gmt_Graph` construction, the toolbox:

1. Parses all vertex and edge equations to identify states, capacitances, and dependencies.
2. Substitutes graph-specific variable names (`x1`, `x2`, ...) for generic symbols (`x`, `xh`, `xt`).
3. Assembles the power balance for each internal vertex by summing signed edge contributions.
4. Divides by the capacitance to produce the final state equation:

$$\dot{x}_i=\frac{1}{C_i}\sum_{i\in V}\sum_{j\in E} M_{ij}P_j$$

where $M_{ij} = +1$ if edge $j$ enters vertex $i$, and $M_{ij} = -1$ if it leaves.

---

## Parameters

| Type | Detected when `Variable` contains | Model classification |
|------|----------------------------------|---------------------|
| Scalar | anything else | Analytical |
| Expression | `"="` | Analytical |
| Lookup | `"interp"` | Numerical |

**Analytical** models support symbolic linearization and parameter substitution. **Numerical** models support simulation only.

---

## Combining Component Models

Individual component models can be combined into a system model using `gmt_Graph.gmt_Combine`. Components connect at shared ports referencing specific edges or vertices.

See [Creating Systems](Creating-Systems) for the full workflow.

---

## Linearization

Analytical models can be linearized via `gmt_ControlModel`, returning `A`, `B`, and affine offset `Z`:

$$\dot{x} \approx Ax + Bu + Z$$

`Z` provides a linear approximation of the nonlinear dynamics without requiring deviation variables from a linearization point.

---

## See Also

[Toolbox Classes](Toolbox-Classes) | [Quick Start](Quick-Start) | [gmt_Graph](gmt_Graph) | [gmt_Vertex](gmt_Vertex) | [gmt_Edge](gmt_Edge)
