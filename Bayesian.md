**bayesian 정리**
```coffee
P(H1|E1) = P(E1|H1) * P(H1) / P(E1) 
P(H1) : H1 의 가정이 맞을 확률 
      ex1 > biased coin (head 가 더 많이 나오는 코인일 것이다.)
      ex2 > 이 위치가 과녁일 것이다. ( location x,y 가 과녁일 것이다. x,y에 따라서 posterior 분포가 생길 것 )  
P(E1) : H1의 가정에 따른 데이터 관찰 확률 + H1의 가정에 따르지 않는 데이터 확률 
      P(E1) = P(E1|H1)*P(H1) + P(E1|~H1)*P(~H1)
      ex1 > 동전의 Head관찰 확률 사기 동전이든 아니든
      ex2 > x,y에 화살이 맞은 확률 거기가 과녁이든 아니든 

P(H1|E1) 은 사후확률로 다음 데이터가 나타나면 Prior를 대체한다. 계속 업데이트
```

**가능한 디자인**
```coffee
내가 관찰한 데이터는 염기서열 데이터 
염기서열 데이터가 유전자의 일부이다.
P(M1) : 해당 염기서열 데이터가 유전자의 일부일 확률
P(D1) : 해당 염기서열 데이터가 출현할 확률 
염기서열 데이터는 10mer로 하자.
#연습
input 데이터 
arabidopsis gene seq 100개
test set chromosome 1 의 일부
```

 | Kmer  | Prior | P(E|H)_gene_1~n | P(E|~H)_gene_1~n |
 | :------------ | :-----------: | :-------------------: | ---------:|


|kmer| init_P| P(E|H)_gene_1~n| P(E|~H)_gene_1~n|

