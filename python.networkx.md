pip install pydot2

```python
%matplotlib inline
import networkx as nx
from networkx.drawing.nx_agraph import graphviz_layout
def PvPNPvA():
    G=nx.Graph()
    G.add_nodes_from(nodes)
    G.add_edges_from(df[['IntA','IntB']].values)
    return G

G = PvPNPvA()
pos = graphviz_layout(G, prog="neato")
c = [] # size
s = [] # color 
#  prog=[‘neato’|’dot’|’twopi’|’circo’|’fdp’|’nop’]
plt.figure(1, figsize=(10, 10))
nx.draw(G,pos,node_color=colors,node_size=20,cmap=plt.cm.rainbow)
# http://matplotlib.org/examples/color/colormaps_reference.html
#  prog=[‘neato’|’dot’|’twopi’|’circo’|’fdp’|’nop’]
```
