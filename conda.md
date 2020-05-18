```sh
# conda 환경 박제
conda env export > KeggNet.requirement.yml
# conda 환경 재구성
conda env create -n KeggNet -f KeggNet.requirement.yml
```