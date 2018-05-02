**큰파일 잘 못 커밋 했을때**

```git filter-branch --tree-filter 'rm go_db/ -rf' HEAD```


**update the changes**

```sh
$  git status
$  git add *
$  git commit -m 'update'
$  git push origin master
```

**마크다운에 그림넣기**
```coffee
![Figure 1] (https://raw.githubusercontent.com/k821209/pipelines/master/ipynb/BAMVIS-GENE/Cre01.g000150.v5.5.merge.all.bam.png "Figure 1")
# 깃에 파일을 올리고 해당 파일을 클릭하면 raw라는 버튼이 뜨는데 그걸 누르고 나오는 주소를 입력한다. 
```

