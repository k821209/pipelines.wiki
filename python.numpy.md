```python
import numpy as np
a1 = np.array(['a', 'b'])
a2 = np.array(['E', 'F'])
np.core.defchararray.add(a1, a2)
#array(['aE', 'bF'], 
#      dtype='<U2')
```



```python
np.put(a,ix,values)
#change values with index
>>> a = np.arange(5)
>>> np.put(a, [0, 2], [-44, -55])
>>> a
array([-44,   1, -55,   3,   4])
```

**random**
```python
# 0~1사이에 한개뽑음 숫자 바꾸면 여러개 뽑음 리스트 리턴
np.random.random_sample(1) 
```
**np.zeros**

np.zeros((5,), dtype=np.int)

**np save**

np.save('maximums.npy', CXY)

**1darray data type convert**
- array = array.as_type(np.float)

**ndarray data type convert**
- df_array = df_array.astype(np.float)

**euclidean distance**
- numpy.linalg.norm(a-b)

**numpy ndarray, unique rows retrieve**
```python
x = np.array([[1,1],[1,1],[2,1],[2,1]])
new_x = [tuple(row) for row in x]
np.vstack(set(new_x))
```
**2d array to 1d array**

```python
a = np.array([[1,2,3], [4,5,6]])
b = a.ravel()

In [14]: b
Out[14]: array([1, 2, 3, 4, 5, 6])
```
