In order to solve the **Predicate 3: No disk leak caused by unreachable objects** (predicate 1 and 2 are solved by using limited solutions) we propose the creation of a new entity, the **Global Garbage Collector** which is responsible for removing unreachable objects from disk. Let’s define an unreachable object in dataClay: 

> “An object in Disk is unreachable if and only if there is no path from a dataClay GC root to the object”

As you can see, we define our own concept of GC root. There are **three kinds of dataClay GC roots**: 
* **Alias**: The alias is a GC root, any object having alias cannot be removed. The object was persisted using an alias and can be required by clients at any time. 
* **Client Session**: Clients are GC root, if the object is being used by a Client it cannot be removed. Example: A persistent object was ‘sent’ to a Client (as an ObjectID). Since we do not know if the Client will require a future execution of it we cannot remove it from disk even if there are no more references inside dataClay. 
* **Traditional GC roots**: Inside a node, any reference from a traditional GC (Threads, JNI, …)  

From those roots we could follow a path to an object following dataClay references:

> A dataClay reference is any representation of a reference using an Object ID  (associations in this node, in a remote node, …) 

Having said that, If an object is unreachable, it must be removed.

**Very volatile objects**: 
We could avoid storing in disk objects that are ‘very volatile’. A very volatile object is an object that is created, used and not assigned to anyone or send to other node. Therefore there is no need to store it. Our solution should take into account this case.

At this point we should define a design for the Global Garbage Collector entity. We have studied four main options for that. 



