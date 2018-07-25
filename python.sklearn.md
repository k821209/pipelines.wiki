**pca model save**
```python
from sklearn.externals import joblib
joblib.dump(pca, 'uniprot.score.ver1.pca.pkl')         # 저장할때
pca      = joblib.load('./uniprot.score.ver1.pca.pkl') # 부를때
```


**데이터를 뽀개서 반복 테스트를 하는 방법들 **

> ShuffleSplit(n_splits=100, test_size=0.2, random_state=0)
100번 반복해서 train, test셋을 만들어준다. 

