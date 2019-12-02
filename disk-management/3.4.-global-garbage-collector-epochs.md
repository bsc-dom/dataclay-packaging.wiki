Garbage Collector epoch is a particular period of time for cleaning objects. On each epoch, a node (or a group of nodes) processes the garbage collection of its objects doing whatever is necessary for that (asking other nodes…). 

We define that a node has a reference to an object if and only if: 
* **Alias**: Any object having an alias have 1 reference pointing to it (only 1 or 0)
* **Federation**: Any federated object have 1 reference pointing to it (only 1 or 0)
* **Memory**: The object is present in the memory of the node. 
* **Other objects**: The object is pointed by another object. 
* **Sessions**: The object is being used by any session. (See previous solution) 

**There’s only a counter of references in the owner node**. It means that, the only node that counts the references explained above is the owner of the object. Therefore, every time a new reference pointing to the object is created by any other node, the owner node must be advised. Given we have only one counter per object, the scalability problem defined in the previous solution is avoided. 

During the epoch of the owner node, the node sends a set of objects IDs of candidates to remove. An object is candidate to remove if and only if its reference counter is zero. Instead of doing a broadcast, the process will follow a Ring, from owner node 1, we ask to neighbor node 2, then the neighbor node 1, … 

![ring](/uploads/44f757a7a11ad8481cc65dc2b76fd769/ring.png)

This, allow us to reduce the latency and the message size. At the beginning we send N candidates objects, but if a node discards some of them then the next message is less heavy. 

When a node receives the message, it checks: 
1. If there is any candidate objects in its memory. If so, remove them from the list, they cannot be removed. 
2. If there is any session using it. If so, remove them from the list. 
3. If there is any ‘pending’ update of reference. We will explain it in detail later. 

In the end, the owner node will receive a list of the objects that can actually be removed. 

What about the references pointed by other objects? As we said before, this information must be send to the owner node every time a new reference is created. As you can see, it might be too many communications. We specify two improvements: 

**Group updates**

We will group the updates of reference counters. Every once in a while we will send some of them to the owners node. In order to avoid memory leaks, we should specify a limitation of Object IDs to update. 

**Keep in memory during epoch**
During the epoch of a node all others nodes keep in memory the information about new references created. They can avoid sending the message by including the information into the ring message. 

# 2018 - update
**RACE CONDITION PROBLEM**
* We are in node 1 epoch
* Node 3 is checking if have any node 1 reference
* Node 4 is sending to Node 2 a node 1 object and Node 2 is associating it to any of its objects.
* Node 4 removes any reference to the node 1 object, and when asked by the ring, say no reference to node 1 (and it’s true).
* Node 1 thinks there is no reference pointing to that object and removes it (but node 2 has it!)
* Same happens if we do another ring message and nodes pass objects and close sessions and other references.

**PERFORMANCE IMPACT**: 
We found a performance impact while having to process counters during GET/STORE in DB operations. 

**SESSION EXPIRATION RACE CONDITION**

If EE1 sends to EE2 an object, the object is retained by a session reference: Session → B, but if the session expires, EE1 can have B references = 0, which is wrong and remove it before EE2 notifies that it has a reference.

![Screenshot_from_2018-09-27_12-14-14](/uploads/f525e8f0cac66acf02f806ff99ba9be7/Screenshot_from_2018-09-27_12-14-14.png)

**ALIAS AND REPLICAS**
If we have N nodes with replicas and we add an alias to any replica, this information should arrive to all nodes (so GC of each node do not remove the replica). 