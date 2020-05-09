flask를 이용해서 함수를 서비스할 수 있음. 
대충 이해한 전체 구조 
외부접속의 최초는 nginx 80 포트를 alias포트로 넘겨줌 
```coffee
 server {
       listen       81; 
       server_name  localhost;

       location / { 
           proxy_pass http://127.0.0.1:3000/;  
       }
    }
```