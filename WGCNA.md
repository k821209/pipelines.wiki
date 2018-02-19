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
# 데이터세트가 괜찮은지 확인하고 구리면 퀄리티 컨트롤 하는 스크립트임. 
gsg = goodSamplesGenesMS(multiExpr, verbose = 3);
gsg$allOK

if (!gsg$allOK)
{
  # Print information about the removed genes:
  if (sum(!gsg$goodGenes) > 0)
    printFlush(paste("Removing genes:", paste(names(multiExpr[[1]]$data)[!gsg$goodGenes], 
                                              collapse = ", ")))
  for (set in 1:exprSize$nSets)
  {
    if (sum(!gsg$goodSamples[[set]]))
      printFlush(paste("In set", setLabels[set], "removing samples",
                       paste(rownames(multiExpr[[set]]$data)[!gsg$goodSamples[[set]]], collapse = ", ")))
    # Remove the offending genes and samples
    multiExpr[[set]]$data = multiExpr[[set]]$data[gsg$goodSamples[[set]], gsg$goodGenes];
  }
  # Update exprSize
  exprSize = checkSets(multiExpr)
}

# 각 세트별로 클러스터링 
sampleTrees = list()
for (set in 1:nSets)
{
  sampleTrees[[set]] = hclust(dist(multiExpr[[set]]$data), method = "average")
}

# 클러스터링 결과 시각화 
# pdf(file = "Plots/SampleClustering.pdf", width = 12, height = 12);
# cannot open file './Plots/SampleClustering.pdf' 에러난다면 다음과 같이. 
pdf(paste('test.pdf',sep = ''), width = 12, height = 12);
par(mfrow=c(2,1))
par(mar = c(0, 4, 2, 0))
for (set in 1:nSets)
  plot(sampleTrees[[set]], main = paste("Sample clustering on all genes in", setLabels[set]),
       xlab="", sub="", cex = 0.7);
dev.off();

```