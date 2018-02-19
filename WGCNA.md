```R
#워킹디렉토리 세팅
getwd();
workingDir = ".";
setwd(workingDir); 

library(WGCNA);

# 왠지 모르지만 해야된다함 
options(stringsAsFactors = FALSE);


femData = read.csv("LiverFemale3600.csv");
maleData = read.csv("LiverMale3600.csv");

# Take a quick look at what is in the data sets (caution, longish output):
dim(femData)
names(femData)
dim(maleData)
names(maleData)
```