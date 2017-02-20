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
colors = [df_tajima.loc[x+'.TAIR10']['TajimaD'] for x in G]
sizes  = np.array([G.degree()[x] for x in G]) * 2
pos = graphviz_layout(G, prog="neato")
#  prog=[‘neato’|’dot’|’twopi’|’circo’|’fdp’|’nop’]
plt.figure(1, figsize=(10, 10))
nx.draw(G,pos,node_color=colors,node_size=sizes,cmap=plt.cm.bwr)
# http://matplotlib.org/examples/color/colormaps_reference.html
#  prog=[‘neato’|’dot’|’twopi’|’circo’|’fdp’|’nop’]
labels=nx.draw_networkx_labels(G,pos)
```

```python
G_lasso = nx.Graph()
nodes = list(df_gene2coef['transcript']) + [sg]
G_lasso.add_nodes_from(nodes)
edges = [[sg,x,{'weight':y}] for x,y in df_gene2coef[['transcript','coefficient']].values ]
G_lasso.add_edges_from(edges)
edgewidth = [ d['weight'] for (u,v,d) in G_lasso.edges(data=True)]
#$pos = graphviz_layout(G_lasso, prog="twopi")
pos = nx.spring_layout(G_lasso,weight='weight')
plt.figure(1, figsize=(30, 20))
#nx.draw(G_lasso,pos=pos)
nx.draw_networkx_nodes(G_lasso,pos=pos)
cbar = nx.draw_networkx_edges(G_lasso,pos=pos, edge_color=edgewidth)
labels = dict(zip(df_gene2coef['transcript'],df_gene2coef['name']))
labels[sg] = sgn
labels=nx.draw_networkx_labels(G_lasso,pos,labels)
plt.colorbar(cbar)
```

```python
def get_onestep(target_node):
    #target_node = 'AT2G38610'
    presubnodes = set([y for x,y in G_ai1.edges(target_node)]) #+ [target_node]
    for gene in presubnodes:
        #if gene == 'AT3G47620':
        #    print (target_node)
        df_scores_ix.loc[gene,'OneStep'] += 1
    subnodes = list(set(presubnodes))
    return subnodes
```

```python
def get_twostep(target_node):
    #target_node = 'AT2G38610'
    
    presubnodes = set([y for x,y in G_ai1.edges(target_node)]) #+ [target_node]
    for gene in presubnodes:
        if gene == 'AT3G27960':
            print (target_node)
        try:
            df_scores_ix.loc[gene,'TwoStep'] += 1
        except KeyError:
            pass
    subnodes = list(set(presubnodes))
    return subnodes
```