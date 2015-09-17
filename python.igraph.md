```python
import igraph as ig

g = ig.Graph() # igraph class 빙의
g.add_vertices(genenumber) # genenumber에는 총 유전자 숫자가 들어간다.   
dicN2G = dict(zip([x[0] for x in enumerate(genelist_total)],[x[1] for x in enumerate(genelist_total)]))
dicG2N = dict(zip([x[1] for x in enumerate(genelist_total)],[x[0] for x in enumerate(genelist_total)]))
# 번호와 유전자 이름을 대응한 딕셔너리를 만들어 둔다. 

for each in df_in.index:
    gn1 = df_in.loc[each][0].split('.')[0]
    gn2 = df_in.loc[each][1].split('.')[0]
    n_gn1 = dicG2N[gn1]
    n_gn2 = dicG2N[gn2]
    g.add_edges([(n_gn1,n_gn2)])  # 앞에서 정해진 번호를 통해 vertex끼리의 link를 만든다.
    edge_idx = g.get_eid(n_gn1,n_gn2) # 방금 추가한 edge의 id가 뭘로 들어갔는지 확인
    g.es[edge_idx]['feature'] = 'homolog' # 해당 edge의 feature를 'homolog'로 라벨

for each in df_arainter.index:
    gn1 = df_arainter.loc[each][0].split('.')[0]
    gn2 = df_arainter.loc[each][1].split('.')[0]
    n_gn1 = dicG2N[gn1]
    n_gn2 = dicG2N[gn2]
    test_g.add_edges([(n_gn1,n_gn2)])
    edge_idx = test_g.get_eid(n_gn1,n_gn2)
    test_g.es[edge_idx]['feature'] = 'interaction' # 해당 edge의 feature를 'interaction'으로 라벨

```
