**Pandas**
http://pandas.pydata.org/pandas-docs/dev/cookbook.html

visualization

http://pandas.pydata.org/pandas-docs/stable/visualization.html

```python
import pandas as pd
df = pd.read_csv('S_total.CG.q.dict.exonmethylv.txt',sep='\t')
print(df)
```
result
```sh
                   genename  TotalM    TotalU  Methylation Level
Vradi02g00170.1           0     831  0.000000           2.747080
Vradi0223s00280.1         0     289  0.000000           0.000000
Vradi06g13740.1           0     679  0.000000           0.000000
Vradi05g10140.1           0     580  0.000000           5.414350
```
**merge**
```sh
>>> A              >>> B
    lkey value         rkey value
0   foo  1         0   foo  5
1   bar  2         1   bar  6
2   baz  3         2   qux  7
3   foo  4         3   bar  8
```
```python
>>> merge(A, B, left_on='lkey', right_on='rkey', how='outer')
   lkey  value_x  rkey  value_y
0  foo   1        foo   5
1  foo   4        foo   5
2  bar   2        bar   6
3  bar   2        bar   8
4  baz   3        NaN   NaN
5  NaN   NaN      qux   7
```
**merge 이후 nan 있는 행/열 지우기**
```python
In [45]: df
Out[45]: 
   one       two     three
a  NaN  0.036220  0.184735
c  NaN -0.271020  1.288393
e  NaN  0.000000  0.000000
f  NaN  0.000000  0.000000
h  NaN -0.059268  0.249698

In [46]: df.dropna(axis=0)
Out[46]: 
Empty DataFrame
Columns: [one, two, three]
Index: []

In [47]: df.dropna(axis=1)
Out[47]: 
        two     three
a  0.036220  0.184735
c -0.271020  1.288393
e  0.000000  0.000000
f  0.000000  0.000000
h -0.059268  0.249698

In [48]: df['one'].dropna()
Out[48]: Series([], Name: one, dtype: float64)
```
**add column**

trait_category라는 column을 새로 만들고 이 것은 QTL_name이라는 기존의 Column의 값을 dicName2Cat이라는 딕셔너리에 키값으로 넣은 뒤 나오는 value값으로 채운다. 
```python
df_soybean_QTL["trait_category"] = df_soybean_QTL["QTL_name"].apply(dicName2Cat.get)
```