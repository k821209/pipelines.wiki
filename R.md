**basics install**

```sh 
R CMD INSTALL --no-test-load cairoDevice_2.23.tar.gz # wget https://cran.r-project.org/src/contrib/cairoDevice_2.23.tar.gz
```
**Change the orders**

```R
> data$V1 <- factor(data$V1,levels = c("Tca", "Gra", "Ptr", "Ccl", "Egr", "Fve", "Mtr", "Vvi", "Sly", "Ath", "Aly", "Cru", "Bra", "Tha"))
```

**R square for linear models**

```R
> data<-read.csv("") 
> test<- lm(V1 ~ V2, data) # V1 엔 x값 V2엔 y값 summary(test)
```