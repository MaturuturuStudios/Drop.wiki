**Definitions**
- camelCasing → nameOfVariable
- PascalCasing → NameOfVariable
- under_score → two_words


**Spacing**
* Space between parameters of a method. Example: method(int one, int two)
* No space between method name and its parenthesis
* Space between values and operators ( x == y ) not ( x==y )
* More rules and examples in [wiki](http://wiki.unity3d.com/index.php/Csharp_Coding_Guidelines)


**Comments**
* Comments in the line above code, not the same line


**Backets**
* Do not put brackets if is optional
* Bracket start in the same line of sentence
* Bracket end in a new line


**Naming**
* Do not use Hungarian notation (append prefix with type of variable, example: strName)
* Do use under_score for member variables with initial underscore if is private ( _a_member_variable )
* Do use under_score for parameters and local variables
* Do use PascalCasing for function, enums, event, and class names without underscore
* Do prefix interfaces names with "I"
* Do not prefix enums, classes, or delegates with any letter