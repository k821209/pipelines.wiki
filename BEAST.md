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
$ treeannotator -burnin 1000 -heights mean test.trees out.txt
```