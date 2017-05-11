**GPU**

https://cloud.google.com/compute/docs/gpus/add-gpus#host-maintenance

**putty connection**

- putty keygen 으로 pub key, private key 만든다. 
- pub key는 구글 클라우드의 meta data의 ssh 란에 업로드. 사용자는 putty로그인 아이디로 해야함. pub key 의 마지막부분이 아이디부분
- putty에 private key를 장착하고 로그인. 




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

