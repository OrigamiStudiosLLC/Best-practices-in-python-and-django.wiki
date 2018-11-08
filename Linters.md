# **Linters**
As we all are well aware of fabric lints, our code is also no different. Little mistakes, stylistic inconsistencies, and dangerous logic are the lints of code. As we all make mistakes and can't expect ourselves to always catch them on time. Mistyped variable names, forgetting a closing bracket, incorrect tabbing in Python, calling a function with the wrong number of arguments, the list goes on and on. Linters help us to identify those problem areas.  

Linters analyze the code to detect various categories of lint. Those categories can be broadly defined as the following:  

**Logical Lint**

  * Code errors  

  * Code with potentially unintended results  

  * Dangerous code patterns  

**Stylistic Lint**

  * Code not conforming to defined conventions  

### Python Linters ###
For Python, we have some super combo linters that are actually multiple linters packaged together. Like **Flake8**, it is capable of both logical and stylistic lint. Some other linters are Pylint, PyFlakes, pycodestyle and pydocstyle.   

In the next section, we are going to explore a very interesting feature of Git, that is Git hooks. The combo of linters with Git hooks is the best automation that helps the developers to improve the code quality.