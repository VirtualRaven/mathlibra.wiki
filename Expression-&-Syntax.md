### Some examples
Before describing details, lets showcase some of the valid expression
* `67*2+1-2`  An simple arithmetic expression 
* `4*sin(3.14)` Function call
* `2*(3+1)`   Using parentheses  

Well not really anything special, but mathlibra does also support implicit multiplication. So let's shorten it a bit
* `4sin(3.14)`
* `2(3+1)`  

Variables are also supported
* `x=43-1`
* `y=2x-1`
* `5(y-1)`
* `4sin(PI)`   

It is also possible declare matrices and vectors
* `v=[1,2,3]` A row vector
* `v=[1|2|3]` A column vector
* `I=[1,0,0|0,1,0|0,0,1]` A 3 by 3 identity matrice  

Scalar and matrice multiplication 
* `2*[1,2,3]` Scalar multiplication
* `2[1,2,3]`  Same as above
* `[1,2,3]*[1|2|3]` Vector multiplication
* `[1,2,3][1|2|3]` Same as above

Strings are in by writing `"Hello world"`

### Values
  Values is any constant representing a number, matrice, vector or string. All valid expression results 
  in an value being created. For example `2*3` takes to values 2 and 3 and creates an new value 6.  

  **Note** Variables are not values but are implicitly converted to values in all contexts requiring it. For example, `2*x` where x has the value 5 is evaluated to 10. Here the multiplication operator takes two values
  and returns an new value. Here x is implicitly converted to the value 5. In the expression `x=2` the assignment operator '=' takes an lefhandside variable and an righthand side value. Thus in this context variables are not implicitly convertedd to values.


### Numbers 
 Numbers in mathlibra is an type of value which represents real  in mathlibra is stored as double
 `42` 

