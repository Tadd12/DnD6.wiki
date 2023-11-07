# Coding Guidelines:
- Line length 127 chars
- Doc length 79 chars
- No trailing whitespaces
- No whitespace before a comma but one after
- Two lines between class and function definitions
- One line between method definitions
- One whitespace before and after all operators (+, -, *, /, etc. )
- One whitespace before and after = except when using a keyword argument

- Variable or function names should follow the PascalCase starting in lower case for example: ``thisIsAVariable1``
- Class names should also follow the PascalCase but starting in upper case for example: ``ThisIsAClass1``
- Signals in past tense example: ``itemDropped``
- Every function and class should have a [comment](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_documentation_comments.html) where the function/class and its input are explained:
```Python
## This can do Something, idk
## firstParameter (str): is the first Parameter
## secondParameter (str or int): is the second Parameter
## returns: (int) Something
func thisCanDoSth(firstParameter, secondParameter):
    ...
```

# Work Flow
- Meaningfull and reasonable commit-messages
- Each pull request must be reviewed by at least one other Member
- No pushes on main without consent by more than 50% of the group.