## ModLang (AMPL extension)

ModLang is a AMPL extension that adds new statements for evaluating python code inside an AMPL model.

## Example

``vector_packing.mod``:

```ampl
# load a vector packing instance from a file
$LOAD_VBP[instance1{I,D}]{"instance1.vbp", i0=1};

var x{I}, >= 0;
# generate an arc-flow model for instance1
# variable declarations and flow conservation constraints will be created here
$FLOW[Z]{_instance1.W, _instance1.w, ["x[%d]"%i for i in _sets['I']]};

minimize obj: Z;
s.t. demand{i in I}: x[i] >= instance1_b[i]; # demand constraints

solve;
display Z;
end;
```

## ModLang Statements

1. `${...}`
 
 * [EVAL](#EVAL): `${expression}`

2. `$CMD{...};`

 * [STMT](#STMT): `$STMT{expression};`
 * [EXEC](#EXEC): `$EXEC{python code};`

3. `$CMD[...]{...};` 

 * [SET](#SET): `$SET[set_name]{values};`
 * [PARAM](#PARAM): `$PARAM[param_name]{values, i0=0};`
 * [VAR](#VAR): `$VAR[var_name]{typ="", lb=None, ub=None};`
 * [CON](#CON): `$CON[constraint_name]{lincomb, sign, rhs};`

4. Additional statements for arc-flow models and vector packing

 * [LOAD_VBP](#LOAD_VBP): `$LOAD_VBP[name]{fname, i0=0, d0=0}`
 * [FLOW](#FLOW): `$FLOW[zvar]{W, w, b, bounds=None}`
 * [GRAPH](#GRAPH): `$GRAPH[Vname, Aname]{W, w, labels, bounds=None}`

### Details

 * <a name="EVAL"></a>**EVAL**: `${expression}`

  Description: is replaced by the result of `eval("expression")`.  
  Examples:  
  ```ampl
  ...
  s.t. con1: x + y <= ${abs((2**7)/5-135)} * z;
  ...
  ```
  is replaced by:
  ```ampl
  ...
  s.t. con1: x + y <= 110 * z;
  ...
  ```

 * <a name="STMT"></a>**STMT**: `$STMT{expression};`

  Description: is replaced by the result of `eval("expression")`.  

  Examples:  

  ```ampl
  ...
  $STMT{"s.t. con1: x + y <= {0} * z;".format(abs((2**7)/5-135))};
  ...
  ```

  is replaced by:

  ```ampl
  ...
  s.t. con1: x + y <= 110 * z;
  ...
  ```
  Note: `$STMT{expression};` is equivalent to `${expression}` ([EVAL](#EVAL)).

 * <a name="EXEC"></a>**EXEC**: `$EXEC{code};`

  Description: evaluates`exec(code)` (i.e., runs python code).  
  Examples:  

  ```ampl
  ...
  $EXEC{
  for i in range(3):
      STMT("var x{0}, integer, >= 0, <= {1};".format(i, i+1))
  };
  ...
  ```
 
  is replaced by:

  ```ampl
  var x0, integer, >= 0, <= 1;
  var x1, integer, >= 0, <= 2;
  var x2, integer, >= 0, <= 3;
  ```

  Note: you call use ModLag commands inside python code as follows:
   * `$CMD[...]{...};` are equivalent to `CMD["..."](...)` in python code;
   * `$CMD{...};` are equivalent to `CMD(...)` in python code.

 * <a name="SET"></a>**SET**: `$SET[set_name]{values};`

  Description: creates an AMPL set  named `set_name`.  
  Examples:  

  ```ampl
  ...
  $SET[A]{range(5)};
  $SET[B]{zip(range(5),range(5))};
  ...
  ```
 
  is replaced by:

  ```ampl
  set A := {0,1,2,3,4};
  set B := {(0,0),(1,1),(2,2),(3,3),(4,4)};
  ```
  Note: Is is possible to call external functions (i.e., `$SET[X]{some_function(...)}`) that return the set.

 * <a name="PARAM"></a>**PARAM**: `$PARAM[param_name]{values, i0=0};`

  Description: creates an AMPL param  named `param_name`.  
  Examples:  

  ```ampl
  ...
  $PARAM[NAME]{"name"}; 
  $PARAM[VALUE]{10};
  $PARAM[D]{{'a': 1, 'b': 2}};
  $PARAM[L0]{[1,2,3], i0=0};
  $PARAM[L1]{[1,2,3], i0=1}; # `i0` is the initial index if `values` is a list
  ...
  ```
 
  is replaced by:

  ```ampl
  param NAME := 'name';
  param VALUE := 10;
  param D := ['a']1['b']2;
  param L0 := [0]1[1]2[2]3;
  param L1 := [1]1[2]2[3]3;
  ```
  Note: Is is possible to call external functions (i.e., `$PARAM[X]{some_function(...)}`) that return the parameter.

 * <a name="VAR"></a>**VAR**: `$VAR[var_name]{typ="", lb=None, ub=None};`
 
  Description: creates an AMPL variable  named `var_name`.  
  Examples:  

  ```ampl
  ...
  $VAR[x]{"integer", 0, 10};
  $VAR[y]{"binary"};
  $VAR[z]{ub=abs((2**7)/5-135)};
  ...
  ```
 
  is replaced by:

  ```ampl
  var x, integer, >= 0, <= 10;
  var y, binary; 
  var z, <= 110;
  ```

 * <a name="CON"></a>**CON**: `$CON[constraint_name]{lincomb, sign, rhs};`

  Description: creates an AMPL constraint  named `constraint_name`.  
  Examples:

  ```ampl
  ...
  $CON[xyz]{[("x1",5),("x2",15),("x3",10)],">=",20};
  ...
  ```
 
  is replaced by:

  ```ampl
  s.t. xyz: +5*x1+15*x2+10*x3 >= 20;
  ```

 * <a name="LOAD_VBP"></a>**LOAD_VBP**: `$LOAD_VBP[name]{fname, i0=0, d0=0}`

  Description: loads a vector packing instance from `fname`.  
  Examples:

  `instance.vbp`:

  ```
  2
  10 3
  4
  3 1 4
  5 2 3
  8 1 1
  4 1 9
  ```

  `model.mod`:

  ```ampl
  ...
  $LOAD_VBP[instance{I,D}]{"instance.vbp", i0=1, d0=0}
  ...
  ```
 
  is replaced by:

  ```ampl
  param instance1_m := 4; # number of different item types
  param instance1_n := 17;# total number of items
  param instance1_p := 2; # number of dimensions
  set I := {1,2,3,4};     # index set for items (starting at `i0`)
  set D := {0,1};         # index set for dimensions (starting at `d0`)
  param instance1_W{D};   # bin capacity
  param instance1_b{I};   # item demands
  param instance1_w{I,D}; # item weights
  ```
  Note: the names for index sets (e.g., `I` and `D` in `$LOAD_VBP[name{I,D}]{...}`) are optional. ` $LOAD_VBP[name{I}]{...}` and `$LOAD_VBP[name]{...}` are valid and the default names for the index sets are `name_I` and `name_D`.

 * <a name="FLOW"></a>**FLOW**: `$FLOW[zvar]{W, w, b, bounds=None}`

 * <a name="GRAPH"></a>**GRAPH**: `$GRAPH[Vname, Aname]{W, w, labels, bounds=None}`


***
Copyright © Filipe Brandão. All rights reserved.  
E-mail: <fdabrandao@dcc.fc.up.pt>. [[Homepage](http://www.dcc.fc.up.pt/~fdabrandao/)]