In order to ensure that our future commits are compliant with a common style, we must configure our cloned repositories to use a pre-commit hook. 

To this end, just copy the file `PersistentObjects/hooks/pre-commit` to your `.git/hooks` directory from the root of your cloned repository.

Notice that this hook requires `pylint`, a static checker for Python code that can be regularly installed with the Ubuntu/Debian package manager: 

`apt install pylint`

or from PyPI in MacOS/Windows:

`pip install pylint`

From now on, all your commits will be reviewed by our checkstyle definitions at `PersistentObjects/checkstyle`, so you will not be able to commit a change if your code is not validated.