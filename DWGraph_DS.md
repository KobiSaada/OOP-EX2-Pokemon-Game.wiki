This class build a graph that defined by nodes and edges. It contain a collection of node with use in Node Class and collection of edge with use in Edge Class.

An object from class DWGraph_DS contain the follow feature:

Nodes - is a collection of HashMap of nodes in the graph.
Edges - is a collection of HashMap of edges in the graph.
EdgeSize - is count of the edges in the graph
MC - is a count of the changes that implement on the graph.
Methods in DWGraph_DS:

GetNode: This method get a key of node and bring the node.
GetEdge: This method get Src and Dest that represented by the key of the desired nodes and bring the edge.
AddNode: This method get node from the user and add it to the grph.
Connect: This method get Src and Dest that represented by the key of the desired nodes and Weight of the edge and make a new edge in the graph.
RemoveNode: This method get a key of node and delete the node and all the edges that connected it.
RemoveEdge: This method get Src and Dest that represented by the key of the desired nodes and delete the edge from the graph.
GetV: This method bring the nodes collection of the graph.
GetE: This method get a key of node and bring the edges collection tha connect to this node.
NodeSize: bring the nodesCount.
EdgeSize: bring the edgesCount.
GetMC: bring the modeCount
Example of DGraph:

Nodes = <NODE1, NODE2, NODE3>
Edges = <EDGE1, EDGE2>
nodesCount = 3
edgeCount = 2
modeCount = 5 (because we add 3 nodes and 2 edges).
