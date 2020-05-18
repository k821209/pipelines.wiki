* flask를 이용해서 함수를 서비스할 수 있음. 
* 대충 이해한 전체 구조 
* 외부세계 -> Docker (3002포트) -> Nginx (8000포트) -> Gunicorn (5000포트)  
```sh
# 설치
sudo apt-get install nginx
```
```sh
> rm /etc/nginx/sites-available/default
> rm /etc/nginx/sites-enabled/default
> vi /etc/nginx/sites-available/thisApp # 아래참조 
> ln -s /etc/nginx/sites-available/thisApp /etc/nginx/sites-enabled/
> service nginx restart
> nginx -t # 에러난다면 시도해보길. 에러메세지를 준다. 
> gunicorn -w 4 -b 0.0.0.0:5000 app:app # 여기서 app은 app.py 파일명에서의 app인듯. 정확히는 모르겠음. 4개의 워크를 사용
```
```nginx
# /etc/nginx/sites-available/thisApp
server{
        listen 8000; # 젤 밖에서 8000포트를 듣는다. 도커가 젤 먼저 제공해주는 8000번 
        server_name thisApp;
        root /api/flaskCsvConverter;
        location / {
                proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
                proxy_set_header Host $http_host;
                proxy_redirect off;
               if (!-f $request_filename) {
                        proxy_pass http://0.0.0.0:5000; # 8000포트를 5000포트에 붙임. gunicorn 이 5000번 사용 
                        break;
                        }
                }
        location /static{
            alias /api/flaskCsvConverter/static;
            proxy_pass http://0.0.0.0:5000; # 마찬가지 
        }
}
```
