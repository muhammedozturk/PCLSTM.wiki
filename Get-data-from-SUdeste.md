########The code presented below calculates the number instances for huge data sets.###########
#Change the path given in read.csv to apply the code.

sayi <- 0
count <- 0
while(length(mydata)>0){
mydata <- read.csv("D:/makaleler/deepLearnTuning/derivativeFreeEnsemble/dataSet/19911_25870_compressed_sudeste.csv/sudeste.csv",nrows=50000,skip=sayi)
mydata[is.na(mydata)] <- 0
sayi <- sayi+50000
count <- count+50000
}
print(count)
