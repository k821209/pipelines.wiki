**Install and run**

```sh
$ screen -S ipnb
$ sudo pip install jupyter
$ sudo jupyter notebook --port 9999 --ip 147.46.xx.xx 
# 원한다면 대상 디렉토리도 지정할 수 있다. check 
$ jupyter notenook --help
```

**SVG display**

```
from IPython.display import SVG, display
filename='/ref/analysis/BAMVIS-GENE/release/Cre01.g005651.v5.5.bamvisgene.svg'
display(SVG(filename))
```