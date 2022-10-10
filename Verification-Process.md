A neighborhood is a set of *n* nodes where the assumption is that at least 2 of the *n* can be trusted at all times and that no more than 1 nodes go down at a time with the either all of the remaining nodes being trusted or at least t of them being trustworthy.  

If this assumption fails, then the network has gone down and can only be returning when a sufficient number of nodes are up.

This code uses Kademlia python code here:
https://github.com/bmuller/kademlia

And also the rcpupd code here:
https://github.com/bmuller/rpcudp

**Case 1:  Only One Neighborhood exists**

It is assumed that the initiator (an IP address external to the network) has access to a trusted node. It is also assumed that none of the nodes are down.

When a requester is sent out, the node will send a receipt so that the initiator knows that they have selected a trusted node.

- Down Process

If 2 nodes go down before this process is completed, then the network is "down" and 1 of the 2 nodes needs to come back up before the others go down.

If a node goes down, then there needs to be a consensus of the node's status in order to exclude it.  If any node is able to reach the node, then it is not considered down.



 