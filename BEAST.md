**beagle path**

/usr/local/lib64/ 에 비글라이브러리를 패스로 잡아줘야한다. 

**check**

다음 명령을 통해 GPU가 잡혀야된다.
```sh
java -jar ../../programs/BEASTv1.8.2/lib/beast.jar -beagle_info
```


**실행**
```sh
$ java -jar ../../programs/BEASTv1.8.2/lib/beast.jar -beagle_GPU -beagle_order 1,2,3 bean_180.xml
$ java -jar ../../programs/BEASTv1.8.2/lib/beast.jar -beagle_GPU -beagle_order 1,2,3 -threads 5 -beagle_scaling always Soybean_select_ver2.xml # site가 많고 sample이 많을땐 저 옵션을 하나 더넣어주면 잘돔
$ treeannotator -burnin 1000 -heights mean test.trees out.txt
```