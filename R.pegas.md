**Tajima D**
```R
# pegas가 안깔려 있을 경우
install.packages("pegas")
```
multiple alignment 를 다음과 같이 parsing, 각 row가 gene. 다음 예는 4개의 서열을 align한 것 
```sh
#seq.dat
a,t,g,c,g,c,g,c,g,g,g,g,g
a,t,g,g,c,c,g,c,g,g,g,c,g
a,t,c,g,g,c,g,c,g,g,c,g,g
a,t,c,g,g,c,g,c,g,g,c,g,g
```
```R
library("pegas")
data <- read.csv("seq.dat",header=F)
data <- as.matrix(data)
data <- as.DNAbin(data)
tajima.test(data)
```
