# Python API

The VPSolver Python API has 3 levels:

* High-level API: high level wrapper functions, easy and direct usage;
* Mid-level API: objects that wrap calls to VPSolver executables;
* Low-level API: direct calls to VPSolver executables.

## Table of Contents

* [High-level API](#high-level-api)
* [Mid-level API](#mid-level-api)
* [Low-level API](#low-level-api)

## High-level API

Example:

```python
from pyvpsolver.solvers import vbpsolver

W = (5180, 2)
w = [(1120,1), (1250,1), (520,1), (1066,1), (1000,1), (1150,1)]
b = [9, 5, 91, 18, 11, 64]

# Solve a vector packing instance:
obj, sol = vbpsolver.solve(
    W, w, b, verbose=False, script="vpsolver_glpk.sh"
)
print "obj:", obj
print "sol:", sol
vbpsolver.print_solution(obj, sol)
```

The high level API (`pyvpsolver.solvers`) includes two solvers: `vbpsolver` (for vector packing) and `mvbpsolver` (for multiple-choice vector packing).

#### Vector Packing Solver functions

How to import: 

* `from pyvpsolver.solvers import vbpsolver`.

How to use:

* `obj, sol = vbpsolver.solve(W, w, b, verbose=False, script="vpsolver_glpk.sh")`
    * Important arguments:
        * `W`: Bin capacity;
        * `w`: Item weights;
        * `b`: Item demands;
        * `script`: VPSolver script that will be used to solve the model.
    * Returns:
        * `obj`: objective value;
        * `sol`: solution.
* `vbpsolver.print_solution(obj, sol)`
    * Important arguments:
        * `obj`: objective value;
        * `sol`: solution.
    * Outputs:
        * The solution formatted.

Examples: [example_vbp.py](https://github.com/fdabrandao/vpsolver/blob/master/examples/vpsolver/example_vbp.py).

#### Multiple-choice Vector Packing Solver functions

How to import:

* `from pyvpsolver.solvers import mvbpsolver`.

How to use:

* `obj, lst_sol = mvbpsolver.solve(Ws, Cs, Qs, ws, b, verbose=False, script="vpsolver_glpk.sh")`
    * Important arguments:
        * `Ws`: Bin capacities;
        * `Cs`: Bin costs;
        * `Qs`: Number of bins available;
        * `ws`: Item weights;
        * `b`: Item demands;
        * `script`: VPSolver script that will be used to solve the model.
    * Returns:
        * `obj`: objective value;
        * `lst_sol`: a list with solutions for each bin.

* `mvbpsolver.print_solution(obj, lst_sol)`
    * Important arguments:
        * `obj`: objective value
        * `sol`: solution
    * Outputs:
        * The solution formatted.

Examples: [example_mvbp.py](https://github.com/fdabrandao/vpsolver/blob/master/examples/vpsolver/example_mvbp.py) and [example_vsbpp.py](https://github.com/fdabrandao/vpsolver/blob/master/examples/vpsolver/example_vsbpp.py).

## Mid-level API

Example:

```python
from pyvpsolver import VPSolver, VBP, AFG, MPS, LP
from pyvpsolver.solvers import vbpsolver

# Create a vector packing instance:
instance = VBP(
    [5180], # bin capacity
    [1120, 1250, 520, 1066, 1000, 1150], # item weights
    [9, 5, 91, 18, 11, 64], # item demands
    verbose=False
)

# Create an arc-flow graph for the instance:
afg = AFG(instanceA, verbose=False)

# Create .mps model for the graph:
mps_model = MPS(afg, verbose=False)

# Solve the model an extract the solution:
out, sol = VPSolver.script("vpsolver_glpk.sh", mps_model, verbose=True)

# Print the solution:
vbpsolver.print_solution(obj, sol)
``` 

How to import:

* `from pyvpsolver import VPSolver, VBP, AFG, MPS, LP`.

Objects:

* `VBP` objects: `VBP(W, w, b, verbose=None)`
    * Important arguments:
        * `W`: Bin capacity;
        * `w`: Item weights;
        * `b`: Item demands.      

* `AFG` objects: `AFG(instance, verbose=None)`
    * Important arguments:
        * `instance`: a `VBP` object.
    * Creates:
        * an arc-flow graph for the vector packing instance.

* `MPS` objects: `MPS(graph, verbose=None)`
    * Important arguments:
        * `graph`: an `AFG` object.
    * Creates:
        * an MPS model.

* `LP` objects: `LP(graph, verbose=None)`
    * Important arguments:
        * `graph`: an `AFG` object.
    * Creates:
        * a LP model.

Examples: [example.py](https://github.com/fdabrandao/vpsolver/blob/master/examples/vpsolver/example.py).

## Low-level API

***
Copyright © Filipe Brandão. All rights reserved.  
E-mail: <fdabrandao@dcc.fc.up.pt>. [[Homepage](http://www.dcc.fc.up.pt/~fdabrandao/)]