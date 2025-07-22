Bunch of missing math methods.

Import : 
```ZenScript
import mods.ctutils.utils.Math;
```


Note : the type Number refers to any of double, float, int, and long. It is not used internally : methods are duplicated. 

Unless otherwise stated, all Number parameters of a method must be the same

| Method | Accepted Types         | Return Type | Note                                        |
|--------|------------------------|-------------|---------------------------------------------|
| max    | Number, Number         | Number      |
| min    | Number, Number         | Number      |
| floor  | double                 | int         |
| ceil   | double                 | int         |
| round  | float                  | int         |
| round  | double                 | long        |
| clamp  | Number, Number, Number | Number      | Clamps first between second and third       |
| abs    | Number                 | Number      | Absolute value                              |
| sin    | double                 | double      |
| cos    | double                 | double      |
| tan    | double                 | double      |
| asin   | double                 | double      | arcsin (inverse sin)                        |
| acos   | double                 | double      | arccos (inverse cos)                        |
| atan   | double                 | double      | arctan (inverse tan)                        |
| sinh   | double                 | double      | Hyperbolic sin                              |
| cosh   | double                 | double      | Hyperbolic cos                              |
| tanh   | double                 | double      | Hyperbolic tan                              |
| sqrt   | double                 | double      | Square Root                                 |
| log    | double                 | double      | Natural (base e) log                        |
| log10  | double                 | double      | Decimal (base 10) log                       |
| random | [No Arguments]         | Double      | Deprecated. Use Math.getRandom().nextDouble |

You can also get an IRandom object with : 
```ZenScript
Math.getRandom(@Optional seed as long);
```