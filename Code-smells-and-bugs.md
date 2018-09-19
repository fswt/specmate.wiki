CODE SMELLS
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
* Unexpected empty source					|19|	No problem because the cust wants a style like that
* Remove this redundant "undefined" 				||	Probably reasonable to resolve that
* Remove this useless assignment to local variable "index".	||	Take a look at lines after index declaration -> did they forget to use the variable there?
* Remove this useless assignment to local variable "compoundId"	||	Take a look at lines after index declaration -> did they forget to use the variable there?
* Remove this useless assignment to local variable "fieldType".	||	Not used at all
* Update or refactor this function so that its implementation 	||	Code duplication 1:1; issues with the Promise?
doesn't duplicate the one on line 18
* Remove this useless assignment to local variable "target" 	||	variables not used; is this method even needed?
etc. in onDropModel
* WFT means el?							||	rename?
* Update or refactor this function so that its implementation 	||	code duplication; lamda to named function?
doesn't duplicate the one on line 171.			
* Update or refactor this function so that its implementation 	||	code duplication; input/output
doesn't duplicate the one on line 83.				
* Remove this useless assignment to local variable "extras".	||	for later use?; but event then -> remove
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

BUGS
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Replace this <i> tag by <em>					||	what is the i tag used for here?; shortcut for some styling?
Move this array "sort" operation to a separate statement.	||	as changed fields is thrown away afterwards do not change?
									why do they return a global variable?