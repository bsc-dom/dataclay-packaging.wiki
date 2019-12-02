How are federated objects collected and removed from disk? In this section we will try to explain some ideas proposed and the final design. 

Remember, from Garbage collector design ([see here](disk-management/3.5. global garbage collector final design)) that:

> We define that a node has a reference to an object if and only if:
> * **Alias**: Any object having an alias have 1 reference pointing to it (only 1 or 0)
> * **Federation**: Any federated object have 1 reference pointing to it (only 1 or 0) [THIS PART IS EXPLAINED HERE]
> * **Memory**: The object is present in the memory of the node.
> * **Other objects**: The object is pointed by another object.
> * **Sessions**: The object is being used by any session ([More info here](3.3. global garbage collector activity counters))

So, our object is not removed if it is **accessible**. 

## Approach 1: Unaccessible object -> object removed 

From now on, we will talk about Master dataClay for the ones that have federated the object, the actual 'owners' of the object and Secondary dataClay for the ones receiving the object. 

** In this approach, dataClay Garbage Collector must not know anything about other dataClays.**

For a secondary dataClay, if the object is unaccessible, it can be removed since it is not possible to use it (no get by alias, no reference). 

For a master dataClay, if the object is unaccessible, it can be removed since it is not possible to use it (no get by alias, no reference). Removing the object in master means stopping 'replication' of fields to all secondary dataClays, actually, means **that every time an object is removed in master, it is unfederated**

**In this approach, *unfederation* is not done by users, it is triggered from master Garbage collector.**

Let's define now some representative use cases to face:

#### First use case (God retention problem in GC slang):

A master dataClay can fill a secondary dataClay of unaccessible objects:

1. a master dataClay D1 federates thousands of objects to secondary dataClay D2 
2. D1 removes accessibility of all those objects. 
3. D2 has N unaccessible objects (garbage, God object retention).

#### Second use case:

1. a master dataClay D1 federates an object without alias to secondary dataClay D2
2. D2 removes the object because the object is not accessible 

#### Third use case:

1. D1 creates an object O1 federates an object with alias to secondary dataClay D2
2. D1 removes the alias (**remember that removing an alias is 'synchronized' to all secondary dataClays**; this will be explained in a special section for Federation and synchronization)
3. D2 removes the object because the object is not accessible 
4. D1 tries to federate an object O2 pointing to O1, but needs to 'refederate O1 again'

First use case is solved in this approach since any unaccessible object is removed.

Third use case is actually solved by using a refederation and one could think that is also a **fault tolerance design**, but first one is not.

Second use case can be faced if we define a different use case, for instance, **an unaccessible object (from secondary) cannot be federated** but controlling this is difficult since we must check references in secondary dataClays! For example: 

1. D1 federates O1 with alias to D2
2. D1 federates O2 without alias, but pointed by O1 to D2 
3. D1 checks if object can be federated by asking D2 if the object is 'accessible' from there. 
4. D2 answers yes, from O1. 

Also we might need more restrictions.

Benefits of this option is that dataClays are not coupled, unfederation is automatic, and no God retention is happening. This aproach is similar to any Garbage Collection design, benefits is that unaccessible objects are cleaned (garbage) automatically and we avoid a Master dataClay filling a secondary dataClay with unaccessible garbage objects (God object retention)

## Approach 2: Federation references

In this approach, federation references are designed like alias references. It means that if the object is federated, it has a reference pointing to it until it is unfederated. 

This approach requires the implementation of an extra field/counting in DataClayObject like hasAlias. 

IMPORTANT: In this approach, an object can be **unaccessible** but have 1 federation reference (not like alias, because alias allow us to access the object, that's the conceptual issue with Garbage collection!!).

#### Timeouts to face God retention problem
In this approach, this will be solved using a **time out**, any unaccessible object but not removed due to federation reference is removed after some time. 

#### Unfederate means remove all accessibility?
In this approach unfederate must be done explicitly (like deleteAlias) and unfederate means deleteAlias in order to make it unaccessible.
In any approach, however, unfederate does not mean remove the object from a secondary dataClay since secondary dataClay could have associated the object to any other.

For all explained above, **dataClay is using the second approach**


 





