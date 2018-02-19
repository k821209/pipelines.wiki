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

# 샘플 세트가 두개일 경우
nSets = 2;

# 각 샘플의 대표 이름을 정해준다. 이후 플롯팅에 사용될 예정
setLabels = c("Female liver", "Male liver")
shortLabels = c("Female", "Male")

# 데이터세트 만드는 과정, 입력데이터를 보면  9번째 열부터 실제 발현 데이터가 시작됨 
multiExpr = vector(mode = "list", length = nSets)

multiExpr[[1]] = list(data = as.data.frame(t(femData[-c(1:8)]))); # 1:8까지를 빼라는 이야기인듯 
names(multiExpr[[1]]$data) = femData$substanceBXH;                # 열 이름 정해줌 
rownames(multiExpr[[1]]$data) = names(femData)[-c(1:8)];          # 행 이름 정해줌 
multiExpr[[2]] = list(data = as.data.frame(t(maleData[-c(1:8)])));
names(multiExpr[[2]]$data) = maleData$substanceBXH;
rownames(multiExpr[[2]]$data) = names(maleData)[-c(1:8)];

# Check that the data has the correct format for many functions operating on multiple sets:
exprSize = checkSets(multiExpr)

# Check that all genes and samples have sufficiently low numbers of missing values.
gsg = goodSamplesGenesMS(multiExpr, verbose = 3);
gsg$allOK

```