Current version of dataClay has some unsupported features for Python class models. Most significant ones are listed below.

* Class attributes and class methods. Attributes and methods can only be accessed at object level, you cannot execute a method or access an attribute from class context.
* Generators and yield statement are not supported.
* Handover of lambda functions. Lambdas can only be used in the context of a single execution environment. That is, lambdas cannot be passed in remote execution requests.
* User-defined decorators. You cannot define your own decorators in Python methods.
* Inheritance. Method overloading or multiple inheritance are not supported. You cannot call super method either.
* Third-party libraries (except numpy). You can assume that classes from Python 2 are available for your data models, but the current version of dataClay does not support the registration of external libraries. The only exception is for numpy which is registered by default in dataClay backends, enabling you to use it from your class models.
* Arbitrary parameters *args and **kwargs.
* Raising exceptions. You can handle exceptions within your methods with try-except blocks, but they cannot be raised.