# Dependency Type Overriding

This description gives some practical tips and tricks for using dependency injection without calling any virtual function. 
You face this situation, especially in the case of mocking objects for testing. But it can be practical in some other cases, especially when you build a system for more target systems.
This description describes tips and tricks allowing: 
- to replace the dependency without significantly modifying the original code and without using virtual functions in product build or make your dependant classes to template class for this purpose;
- to replace dependencies independently from another dependency replacing. So that, it is enough to define only that dependency replace what you want to change, and you don't have to define the default dependencies again;
- to replace a dependency without using macros and precompiler switches;
- to hide the implementation details of your product from users, if you deliver a third-party product.
You can use this programming method only in the C++ language.


With this method, we override dependencies at compile time by replacing the type of dependencies. It follows the requirement that you build the same code with more dependency sets and more build config. In addition, this method has to be easy to use.




