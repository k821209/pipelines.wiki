** google drive mount **

```python
from google.colab import drive
drive.mount('/content/drive')
basedir = '/content/drive/My?Drive/Drought_gene_preparation'
basedir_py = '/content/drive/My Drive/Drought_gene_preparation/' # 파이선 코드에서 불러 쓸때 ? 붙이니까 안됨. 
```