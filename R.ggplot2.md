칼라 테마들

http://www.cookbook-r.com/Graphs/Colors_(ggplot2)/


```R
library(ggplot2)
data<-read.table('file.Rin',header=F,sep='\t')
```

**Peak annotation**

```R
> head(data)
   V1        V2
1 Aly 0.2766870
2 Aly 0.0920515
3 Aly 0.5407250
4 Aly 0.6232970
5 Aly 0.6338910
6 Aly 0.9712740
```

```R
library(ggplot2)
library(grid)
library(plyr)
densMode <- function(x){
    td <- density(x)
    maxDens <- which.max(td$y)
    list(x=td$x[maxDens], y=td$y[maxDens])
}
xdat <- ddply(data,"V1",transform,val_mean=signif(densMode(V2)$x,3), med.x = signif(densMode(V2)$x,3), med.y=signif(densMode(V2)$y,3))
hp <- ggplot(data=data, aes(x=V2)) +  geom_density() + geom_vline(aes(xintercept=val_mean),xdat, color="red",linetype="dashed",size=1) + theme_bw()
hp<- hp + 
    facet_grid(V1 ~ .) + 
    geom_text(data = xdat, aes(x=med.x,y=med.y,label=val_mean,size=10)) + xlim(0,1)
hp
```