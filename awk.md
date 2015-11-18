**column 추가 명령**

```sh
$ awk -v OFS='\t' '{print $0,"test"}' Alyrata_107.fa.ver2_tabout.csv.parsed.ver1.csv.ltrdist
# -v OFS='\t' 프린트할때 delimiter로 tab을 사용함
```