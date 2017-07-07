**현재 python 버전으로 jupyter kernel 사용하려면**

https://stackoverflow.com/questions/39007571/running-jupyter-with-multiple-python-and-ipython-paths

```sh
python -m ipykernel install
``` 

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