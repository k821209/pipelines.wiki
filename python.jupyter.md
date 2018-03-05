## YOUTUBE넣기
```python
from IPython.lib.display import YouTubeVideo
YouTubeVideo('b_pTxGu2L04')
```
## password 설정방법

http://goodtogreate.tistory.com/entry/IPython-Notebook-%EC%84%A4%EC%B9%98%EB%B0%A9%EB%B2%95

## jupyter 에 LD_LIB_PATH 안먹을때 

https://github.com/jupyter/notebook/issues/1290


**python3 kernel 깔기**

```sh
pip3 install --upgrade setuptools pip # 위젯 에런지 먼지 나면.
pip3 install jupyter
ipython3 kernelspec install-self
```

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