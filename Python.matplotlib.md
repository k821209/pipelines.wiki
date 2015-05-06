**figure size**
- figure(num=None, figsize=(8, 6), dpi=80, facecolor='w', edgecolor='k')

**subplots legend**

용법 : plt.figlegend([1.],[2.],3.)

1. 분류를 위해 준비해둔 dicCat2num 딕셔너리의 colors mapping (colors는 seaborn) 를 mpathes.Patch 인스턴스 리스트
2. 각 인스턴스들에 해당하는 라벨 리스트
3. 레전드 위치
```python
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
colors = sns.color_palette("deep", 20)
plt.figlegend([mpatches.Patch(color=colors[x]) for x in dicCat2num.values()],list(dicCat2num.keys()),'upper right')
```

**savefig시에 짤릴때 추가**

``` python
plt.gcf().subplots_adjust(bottom=0.15)
```