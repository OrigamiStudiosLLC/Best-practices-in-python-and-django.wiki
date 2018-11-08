# Documentation
Proper documentation is always a must for the quality of code. It improves the maintenance, development and knowledge transfer to other developers.
For python, follow the [PEP 257's](https://www.python.org/dev/peps/pep-0257/) docstring guidelines.  

All the functions and classes should include the docstrings. Docstrings should include the purpose, arguments with data types, description and return type.   
E.g.  

* **One-line docstrings.**  

For one liner docstrings, please keep the closing `"""` on the same line.  

```
#!python
"""Return the pathname of ``foo``."""
```
* **Multi-line docstrings.**  
```
#!python
def print_name(name):
"""
Prints the name.
:param str name: Name of object.
:rtype str
"""
    return name
```