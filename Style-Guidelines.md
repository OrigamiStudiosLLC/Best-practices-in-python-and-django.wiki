# **Style Guidelines**
The purpose of this style guide is to facilitate the goal of making code easy to read, maintain, and extend.
[PEP 8](https://www.python.org/dev/peps/pep-0008/) provides the coding conventions for Python code. It is fairly common for Python code to follow this style guide. It’s a great place to start since it’s already well-defined.

**Naming Conventions**  

* **Variables, functions, methods, packages and modules** should be in lower case with underscores.  
E.g. `lower_case_with_underscores`

* **Classes and exceptions** should be in CamelCase.   
E.g.`CapWords`

* **Constants** should be in upper caps with underscores.  
E.g. `ALL_CAPS_WITH_UNDERSCORES`  

* **Protected methods and internal functions** should get start with single underscore.  
E.g. `_single_leading_underscore(self, ...)`  

* **Private methods** should gets start with the double underscores.  
E.g. `__double_leading_underscore(self, ...)`  

* **Line Length** of 79-120 characters is fine.
 
* Avoid one-letter variables.  

* Should not use keywords as variable names.  

* Avoid redundant labeling.  
  Yes:  
```
#!python
import audio

core = audio.Core()
controller = audio.Controller()
```  
  No:  
```
#!python
import audio

core = audio.AudioCore()
controller = audio.AudioController()
```
* Prefer "reverse notation".  
  Yes:  
`elements = ...`  
`elements_active = ...`  
`elements_defunct = ...`  
  No:  
`elements = ...`  
`active_elements = ...`  
`defunct_elements ...`  
* Never use the characters `l` (lowercase letter el), `O` (uppercase letter oh), or `I` (uppercase letter eye) as single character variable names. In some fonts, these characters are indistinguishable from the numerals one and zero.  

**Indentaion**   
Use 4 spaces per indentation level.  
Continuation lines should align wrapped elements either vertically using Python's implicit line joining inside parentheses, brackets and braces, or using a hanging indent. When using a hanging indent, the following should be considered; there should be no arguments on the first line and further indentation should be used to clearly distinguish itself as a continuation line.  
Yes:  
```
#!python
# Aligned with opening delimiter.  
foo = long_function_name(var_one, var_two,
                         var_three, var_four)

# More indentation included to distinguish this from the rest.  
def long_function_name(
        var_one, var_two, var_three,
        var_four):
    print(var_one)

# Hanging indents should add a level.
foo = long_function_name(
    var_one, var_two,
    var_three, var_four)
```
No:  
```
#!python
# Arguments on first line forbidden when not using vertical alignment.
foo = long_function_name(var_one, var_two,
    var_three, var_four)

# Further indentation required as indentation is not distinguishable.
def long_function_name(
    var_one, var_two, var_three,
    var_four):
    print(var_one)
```