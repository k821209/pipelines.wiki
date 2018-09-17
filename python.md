**병렬화**

https://m.blog.naver.com/townpharm/220951524843
https://stackoverflow.com/questions/8533318/multiprocessing-pool-when-to-use-apply-apply-async-or-map

**인코딩**

https://financedata.github.io/posts/faq_crawling_data_encoding.html

**숫자 앞에 0 붙이기**
```python
'10'.zfill(10)
# 결과 : '0000000010'
```

**진법변환**

```python
# 10진수 -> n 진수
def convert(n, base):
    T = "0123456789ABCDEF"
    q, r = divmod(n, base)
    if q == 0:
        return T[r]
    else:
        return convert(q, base) + T[r]
# n 진수 -> 10진수
int( '12345', 7 )
```

**regular expression**
```python
re.search('AT[0-9]G[0-9]+',text.upper()).group(0)
```
**coloring the letters**

http://www.lihaoyi.com/post/BuildyourownCommandLinewithANSIescapecodes.html

**combination**

```python
import itertools as it
list(it.combinations([1,2,3,4],2))
```
```
result : [(1, 2), (1, 3), (1, 4), (2, 3), (2, 4), (3, 4)]
```

**intersection**

```python
list(set(list1).intersection(list2))
```

**string_list to list**
```python
import ast
x = ast.literal_eval('''['Cre03.g149050.t1.1.v5.5', 'Cre03.g149100.t1.2.v5.5']''')
x
```
**data type**

http://docs.scipy.org/doc/numpy-1.10.1/user/basics.types.html

**reverse dictionary**
```python
dicChr2N          = {b:a for a,b in dicN2chr.iteritems()}
```
**import**

```python
import sys
sys.path.append('../')
```


**cigar parsing**

http://okko73313.blogspot.de/2012/04/using-regular-expressions-to-analyze.html
```python
In [60]: match = re.findall(r'(\d+)(\w)', '40M25N5M')

In [61]: match
Out[61]: [('40', 'M'), ('25', 'N'), ('5', 'M')]
```


**pickle**

```python
pickle.dump( favorite_color, open( "save.p", "wb" ) )
favorite_color = pickle.load( open( "save.p", "rb" ) )
```