**Aspera download**

만약에 SRR304976.sra를 받고 싶다면 절대주소는 다음과 같다.

/sra/sra-instant/reads/ByRun/sra/SRR/**SRR304**/**SRR304976**/**SRR304976.sra** 

```sh
$ ~/.aspera/connect/bin/ascp  -i /home/k821209/.aspera/connect/etc/asperaweb_id_dsa.openssh -k 1 -T -l200m anonftp@ftp.ncbi.nlm.nih.gov:/sra/sra-instant/reads/ByRun/sra/SRR/SRR304/SRR304976/SRR304976.sra ./
```