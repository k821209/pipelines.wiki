**Pandas**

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
merge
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
