# **Git Hooks**
Git hooks, an interesting feature of Git, is a way to fire off custom scripts when certain important actions occur. Basically, Git hooks is of two types: client-side and server-side. Our concern is only with client-side hooks and to be more specific, pre-commit hook.  

If you are not using the Git, other version control systems have also similar methods to run scripts before or after some action in the system.  

The main reason to cover Git hooks in this code quality wiki is that Git hooks can be set up to run your linters before committing. Yes, we can automatically fire the linters before committing our code.  By this, we can block any new code that doesn’t meet quality standards.  

Pylint, flake8, isort are some of those linters that we should use in pre-commit hooks to verify the quality. Pre-commit will not allow you to commit your code unless your code passes all the linters.  

While this may seem drastic, forcing every bit of code through a screening for lint is an important step towards ensuring continued quality. Automating that screening at the front gate to your code may be the best way to avoid lint-filled code.