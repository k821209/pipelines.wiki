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