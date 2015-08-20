## Welcome to the SGA wiki!
SGA is Sora GraphLib for analysis. It's a C++ library for graph building and analysis.

### Hello Graph:

Source code:

```cpp
#include <cstring> /* for size_t */
#include "Graph.h"
#include "Node.h"
#include "Edge.h"

int main(int argc, char *argv[])
{
	/* directed graph, to create an undirected, we add false to the constructor */
	GraphLib::Graph *g1 = new GraphLib::Graph();
	std::size_t count = 5;

	for(std::size_t i=0; i<count; i++)
		g1->createNode();

	
	/* Link edges */
	g1->link(0, 1);
	g1->link(0, 3);
	g1->link(1, 2);
	g1->link(1, 4);
	g1->link(3, 4);

	/* calculate adj matrix */
	g1->calculateAjdMatrix();

	/* calculate page rank */
	g1->calculatePageRank();
}
```
PageRank output:

```
        Node 0:         0.15
        Node 1:         0.21375
        Node 2:         0.240844
        Node 3:         0.21375
        Node 4:         0.422531


        Total PR: 1.24088
```

Created Dot file:
```dot
digraph g{
	3 -> 4;
	1 -> 2;
	0 -> 1;
	0 -> 3;
	1 -> 4;
}
```

To plot it, graphviz may be used to generate images from .dot:

`dot -Tpng mygraph.dot > plot.png`

Which produces:

![Awesome graph is awesome](http://sora.eliteheberg.fr/uploads/plot.png)

### Other screenshots:
![](http://sora.eliteheberg.fr/uploads/graph.png)
### Documentation:
* Creating Graph, nodes and edges
* Features
* Clustering
* Generating DOT, GML and CSV graphs

