
```sh
# https://cloud.google.com/sdk/downloads 
gcloud auth login --no-launch-browser # 시키는대로 하면 해당 VM은 로긴된 상태가 되어 너의 버킷을 사용할 수 있을 것이다. 업로드가능. 
gcloud config set project droughtnet-1470***  # 프로젝트를 등록해줘야함.

# download speed up (crcmod install) 
apt-get install gcc python-dev python-setuptools
apt-get install python-pip
pip install -U crcmod

gsutil cp -r ./References/Creinhardtii/ gs://references/ # 이런식으로 VM의 파일을 버킷으로 올릴 수 있다. 
```

