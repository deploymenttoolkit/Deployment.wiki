# Scripting Basics

The scripting language was designed to be simple to use and fast to process. The fundamentals are very simple:
* Each "Group" starts with a '(' and ends with a ')'
* Each "Group" can have exactly one condition OR multiple "Sub-Groups"
* "Sub-Groups" can be connected via 'And' or 'Or'
* Everything is a either a number or a string
  * Strings support 'Equal (==)' or 'NotEqual (!=)' as operators
  * Numbers support 'Equal (==)', 'NotEqual (!=)', 'Greater (>)', 'GreaterEqual (>=)', 'Less (<)' or 'LessEqual (<=)' as operators
  * Regardless of the type, everything is enclosed in a starting ' and ending '
* Strings and numbers cannot be mixed
* Every variable starts and ends with a '$' sign
* Every function starts and ends with a '$' sign
  * Functions can have zero, one or multiple parameters
  * Every function must contain an opening '(' and a closing ')'. Functions containing those characters are interpreted as variables
* Everything is case-sensitive if not told otherwise

## Some examples
### String examples
`('' == '')`  
Checks if empty string equals an empty string.  
Result: true

`('first' == 'second')`  
Checks if 'first' equals 'second'.  
Result: false

`('first' != 'second')`  
Checks if 'first' does not equal 'second'.  
Result: true

### Number examples
`('1' < '2')`  
Checks if '1' is smaller than '2'.  
Result: true

`('1' > '2')`  
Checks if '1' is greater than '2'.  
Result: false

`('1' >= '1')`  
Checks if '1' is greater or equal to '1'.  
Result: true

### Groups
`(('1g1' == '1g2') And ('2g1' == '2g2'))`  
Checks if group 1 and group 2 are both true.  
Result: false  

`(('1' > '2') Or ('1' < '2'))`  
Checks if group 1 or group 2 are true.  
Result: true