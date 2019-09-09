**Why:**
* Code written as independent modules are best suited for porting, which enables us to plug in/out different implementations for the same functionality.
* Modular code also lets us develop code using various technologies that best suits any particular module.
* Easy to reuse across the applications. The lesser the code is dependent on other code easier it will be make changes.
* Keeping the code modular also helps in easily scaling any particular module.
* With modularity the number of lines/files in the code will be reduced so it will be easier to understand, debug, test and maintain.
* Keeping the code modular helps new developers to quickly get up to speed with the development.

**How:**
* Encapsulate the code of a module and expose only the interfaces to outside world, with this the clients can stay unaffected if any changes are made in the module.
* Microservices architecture can be treated as one of the examples of modularity.Code can be maodularised by breaking down the inter dependent code into a standalone microservices and exposing API for other services to consume.
* Large pieces of code should be broken down into smaller functions/methods.

In Java, Modularity can be achieved by making use of Java 9 modules.
With Java 9 modular development:
* Dependencies are defined explicitly using a module descriptor file.
* The internals of any modules are encapsulated
* To work with the encapsulated code, a set of well defined interfaces are exposed to the outside world. The encapsulated code can be changed without affecting the clients that are dependent on the module.

