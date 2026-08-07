Component models are a subclass of the `gmt_Graph` superclass which allows inheriting properties and methods from the superclass. Component and system models share the identical structural. There are five classes required to create a graph model including `gmt_Edge`, `gmt_Vertex`, `gmt_Parameter`, `gmt_Input`, and `gmt_Port`. All five classes are used to create object arrays for their respective classes. Each object defines a unique instance of each class that are combined together to create a component model. Below is simple example of creating a `gmt_Tank` component.

**Note: The first line of code defines the model tank `gmt_Tank` as being a subclass of the `gmt_Graph` denoted by the `<`**

**Note: Passing `varargin{:}` to the superclass constructor forwards optional arguments like `"InitCon"` and `"BuildSim"` so users can set them at construction time.**

## Class Structure

```matlab
% Defines a Fluid Tank

%% Class Defintion and Superclass Reference
classdef gmt_Tank < gmt_Graph

    %% Properties 
    properties
    end

    methods
        %% Constructor Method
        function obj = gmt_Tank(ObjectName,varargin)

            % Define Vertex Object Array
            Vertex(1) = gmt_Vertex("Temperature","cp_f*x2*x_dot","Units","K");
            Vertex(2) = gmt_Vertex("Mass","x_dot","Units","kg");
            Vertex(3) = gmt_Vertex("Mass Conservation","x","External",true,"Units","kg");
            Vertex(4) = gmt_Vertex("Source Temperature","x","External",true,"Units","K");
            Vertex(5) = gmt_Vertex("Sink Temperature","x","External",true,"Units","K");
            Vertex(6) = gmt_Vertex("Internal Sink Temperature","x","External",true,"Units","K");

            % Define Edge Object Array
            Edge(1) = gmt_Edge("Advection In","cp_f*u1*xt");
            Edge(2) = gmt_Edge("Advection Out","cp_f*u2*xt");
            Edge(3) = gmt_Edge("Tank Fill Rate","(u1-u2)");
            Edge(4) = gmt_Edge("Advection Tank Fluid","cp_f*(u1-u2)*xt");

            % Define Edge Matrix
            EdgeMatrix = [4, 1; ...
                          1, 5; ...
                          3, 2; ...
                          1, 6];

           % Define Parameter Object Array
            Parameter(1) = gmt_Parameter("Fluid Specific Heat","cp_f",3300,"Units","J/(kg*K)","Common",true);

            % Define Input Object Array 
            Input(1) = gmt_Input("u1","Inlet Mass Flow 1","Units","kg/s");
            Input(2) = gmt_Input("u2","Outlet Mass Flow 1","Units","kg/s");

            % Define Connection Port Object Array 
            Port(1) = gmt_Port("EdgeConnection",1,"Thermal");
            Port(2) = gmt_Port("EdgeConnection",2,"Thermal");

            % Creates Tank Object 
            obj@gmt_Graph(ObjectName,EdgeMatrix,Edge,Vertex,Parameter,Input,Port,varargin{:});

        end
    end
end
```

## Key Design Decisions

**Vertices:** Define the state variables in the component model. Internal vertices are computed internally within the model whereas external vertices are boundary conditions or disturbances.

**Edges:** Define the power flow equations between connecting vertices. Internal edges are computed internally within the model whereas external edges are boundary conditions or disturbances.

**Parameters:** Define the parameterization of the model. Common parameters are shared across components when creating system models such as fluid density or specific heat. 

**Ports:** Define the how the component model can be connected to other component models. An `EdgeConnection` defines the port as connecting a shared edge whereas `VertexConnection` defines the port as a connecting a shared vertex. The `ElementNumber` is the 1-based index into the `Edges` or `Vertices` arrays passed to the constructor. The last input argument is used to define the energy domain of the port connection to avoid erroneous model connections.

**EdgeMatrix:** Define how edges and vertices are connected together. 

**Inputs:** Define the control input variables, description, and units associated with component model.

## Tips
- Component models are self-contained, users of the component model will at most be updating the model parameterization when creating an object
- Use a descriptive vertex and edge name specific to the model (e.g. fluid temperature). GMT will add a parent prefix when combining into system model (e.g.Tank: fluid temperature). 
- Test component model standalone before combining into system model

## See Also
[gmt_Vertex](gmt_Vertex) | [gmt_Edge](gmt_Edge) | [gmt_Parameter](gmt_Parameter) | [gmt_Port](gmt_Port) | [Component Library](Component-Library) | [Creating Systems](Creating-Systems)
