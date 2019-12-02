Our problem does not have only one possible solution. In fact there are many options. Let’s try to satisfy each predicate. 

### Predicate 1: No disk leak caused by make persistents
In order to solve this problem we propose to **limit the space available per each user**. It means that each user in dataClay will have a maximum space to consume. If we have 1TB of disk and 1000 users, each one could have 1GB of available space. We should not include unreachable objects in the user’s quota. 

Also, we should **limit the maximum number of users** because otherwise, if we decide to offer 1GB per user, and we have 10000 users, they are easily going to consume the 1TB of disk available. 

With both limits, we avoid this disk leak situation. 

### Predicate 2: No disk leak caused by replicas
Currently, replicas are created by users. If the space consumed by a replica is included in the user’s disk quota explained before, we also solve this disk leak. However, it is important to take into account that replicas might not be responsibility of the users. 

### Predicate 3: No disk leak caused by unreachable objects
As explained before, an unreachable object is an object that cannot be used anymore in dataClay. The volatile system shows us that we cannot delegate this ‘cleaning’ task to the clients. In a traditional application, Java Garbage Collectors were created to facilitate the task of cleaning. In our case, we will need a kind of Garbage Collector to remove unreachable objects from disk. See Global Garbage collector section.