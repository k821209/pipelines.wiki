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
