**clustering**
```python
fig = plt.figure(figsize=(5,50))
ax  = fig.add_subplot(1, 1, 1)
X   = df.values
y   = df.index
linkage_array = complete(X)
Z   = dendrogram(linkage_array,orientation='left',labels=y,ax=ax)
ax.tick_params(axis='x', which='major', labelsize=15)
ax.tick_params(axis='y', which='major', labelsize=8)
```

```python
from scipy.cluster.hierarchy import dendrogram, linkage
import  pandas as pd 
import matplotlib.pyplot as plt
import numpy as np
from sklearn import preprocessing
from matplotlib.pyplot import cm
from scipy.cluster import hierarchy
import matplotlib as mpl

df_samplewise = df_count_ix.loc[cand_ix]
fig = plt.figure(figsize=(8,8))

cmap = cm.tab20(np.linspace(0, 2, 20))
hierarchy.set_link_color_palette([mpl.colors.rgb2hex(rgb[:3]) for rgb in cmap])
# 클러스터링 
X = df_samplewise.values # 값만으로 이루어진 메트릭스 
mm = preprocessing.MinMaxScaler()
X = mm.fit_transform(X.T).T
y = df_samplewise.index
df_samplewise_scaled = pd.DataFrame(X,index=df_samplewise.index,columns=df_samplewise.columns)

ax1 = fig.add_axes([0.09, 0.1, 0.2, 0.6])
Z = linkage(X, 'average')
#dn = dendrogram(Z)
dn = dendrogram(Z,orientation='left',color_threshold=0.8,ax=ax1) # 트리의 해상력을 높일때 threshold를 바꿔보면된다. 
ax1.set_xticks([])
ax1.set_yticks([])
zix = dn['leaves']

axmatrix = fig.add_axes([0.3, 0.1, 0.6, 0.6])
im = axmatrix.matshow(X[zix,:], aspect='auto', origin='lower', cmap="YlGnBu")
axmatrix.set_xticks([])
axmatrix.set_yticks([])
plt.show()

# 엑셀에 색깔 정보 넣어서 저장하기 

dicIndex2color = dict(zip(df_samplewise.index[dn['leaves']],dn['leaves_color_list']))
df_samplewise['color'] =  [dicIndex2color[x] for x in df_samplewise.index]
df_samplewise_scaled['color'] = [dicIndex2color[x] for x in df_samplewise.index]
```


```python
from scipy.cluster.hierarchy import dendrogram, linkage
import  pandas as pd 
import matplotlib.pyplot as plt
import numpy as np
from sklearn import preprocessing
from matplotlib.pyplot import cm
from scipy.cluster import hierarchy
import matplotlib as mpl

cmap = cm.tab20(np.linspace(0, 2, 20))
hierarchy.set_link_color_palette([mpl.colors.rgb2hex(rgb[:3]) for rgb in cmap])
# 클러스터링 
X = df_samplewise.values # 값만으로 이루어진 메트릭스 
Z = linkage(X, 'ward')

fig = plt.figure(figsize=(25, 10))
dn = dendrogram(Z)
#dn = dendrogram(Z, orientation='left',color_threshold=10) # 트리의 해상력을 높일때 threshold를 바꿔보면된다. 
zix = dn['leaves']


# 계층 클러스터링 이후 색깔에 해당하는 요소들을 가져오기. 
q_color = 'c'
m = np.array(dn['color_list']) == q_color
t,b = int((min(np.array(dn['icoord'])[m][:,1])-5)/10),int((max(np.array(dn['icoord'])[m][:,2])-5)/10)
target_samples = df_samplewise.index[zix][t:b+1]


# 엑셀에 색깔 정보 넣어서 저장하기 
key = []
value = []
for c in set(Z['color_list']):
    if c == 'b':
        continue
    q_color = c
    m = np.array(Z['color_list']) == q_color
    t,b = int((min(np.array(Z['icoord'])[m][:,1])-5)/10),int((max(np.array(Z['icoord'])[m][:,2])-5)/10)
    target_samples = df_selected.index[zix][t:b+1]
    key += list(target_samples)
    value += [c]*len(target_samples)

dicIndex2color = dict(zip(key,value))
df_selected['color'] =  [dicID2color[x] for x in df_selected.index]
df_selected.to_excel('selected_genes_color.xlsx')

# color html creation 
# http://nbviewer.jupyter.org/gist/vals/150ec97a5b7db9c82ee9
```