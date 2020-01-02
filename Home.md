Welcome to the OBeEX2 wiki!
This project represent 5 calsses:
- Node Class:
This class will build a single node.
Each node contains:
Key - the ID of the created node in the graph.
Tag - the tag of the current node is going to change if we will visit the nod .
Weight - Each node will have a weight that will represented the cost that will take you to get throw this node.
Location - Each node will have a location (x,y,z) . it will help us after to build the graph.
Info - this is for us to have info on what we are working on.
-Edge Class:
This class will build a single node.
Each Edge contain:
Src - from witch nod the edge is coming from (we will find this node with his key).
Dest - the detestation of the edge . that mean the node we are headed to (we will find this node with his key) .
Tag - the tag of the current edge is going to change if we will pass this edge. 
Weight - Each edge will have a weight that will represented the delay that will cost you If you choose this edge.
Info- this is for us to have info on what we are working on.
-DGraph Class
Main Methods in DGraph:
AddNode: This method add nodes to the grph.
Connect: This method make the edge in the graph.
RemoveNode: This method delete certain node and all the edges that connected it.
RemoveEdge: This method delete certain edge from the graph.
GetV: This method bring the nodes collection of the graph.
GetE: This method bring the edges collection of the graph.


