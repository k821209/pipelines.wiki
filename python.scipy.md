**clustering**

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
```