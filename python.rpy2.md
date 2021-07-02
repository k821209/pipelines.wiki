**R install** 
```
apt install r-core
# which R 을 통해 어느 R을 실행하게 되는지 확인
pip3 install rpy2==2.7.9
```

**rpy2 deseq2**

```python
import pandas as pd
from sklearn.ensemble import ExtraTreesClassifier,RandomForestClassifier
from sklearn.preprocessing import StandardScaler,scale
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sb

df_circa_count = pd.read_pickle('./circa_count.pk')

df_circa_count_col = df_circa_count[df_col.columns] # df_col 에서 column order를 잡는다. 
df_circa_count_ntrc = df_circa_count[df_ntrc.columns]
c_all_ordered = list(df_col.columns) + list(df_ntrc.columns)

from rpy2 import robjects
import rpy2.robjects.numpy2ri
robjects.numpy2ri.activate()
from rpy2.robjects.packages import importr
from rpy2.robjects import Formula,pandas2ri
pandas2ri.activate()
deseq = importr('DESeq2') # 패키지는 그냥 R 실행해서 깔아주는게 좋음. package 못찾는다고 그러면 lib_loc 잡아주면 된다고함. 
                          # https://bioconductor.riken.jp/packages/3.0/bioc/html/DESeq2.html
data = df_circa_count_col.values

d = {}
categories = ('1','1','1','2','2','2') * 2 # 실험디자인 지정. 
d["key_1"] = robjects.IntVector(categories)
dataframe = robjects.DataFrame(d)
design = Formula("~ key_1")

# https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html#interactions
# 이렇게 가능 Multi factor design
categories = tuple(c_cat) # 실험디자인 지정. 
d["treat"] = robjects.StrVector(treat)
d["type"] = robjects.IntVector(typ)
dataframe = robjects.DataFrame(d)
design = Formula("~ type + treat + type:treat")

# Create the design matrix, and run DESeqDataSetFromMatrix
dds         = deseq.DESeqDataSetFromMatrix(countData=data, colData=dataframe,design=design)
dds_deseq   = deseq.DESeq(dds)
dds_results = deseq.results(dds_deseq)

mat_obj = dds_results.slots['listData']

# df_deseq = pandas2ri.ri2py_dataframe(mat_obj)
# df_deseq.index = mat_obj.names
# df_deseq = df_deseq.T 

df_deseq = pd.DataFrame(dict(zip(mat_obj.names, map(list,list(mat_obj))))) # rpy3부터는 이렇게

df_deseq['gene'] = df_circa_count_col.index
df_deseq_col = df_deseq


```

