nr database to gpu format db
```sh
~/programs/gpu-blast-1.1_ncbi-blast-2.2.28/ncbi-blast-2.2.28+-src/c++/GCC480-ReleaseMT64/bin/makeblastdb -in ./nr -out ./sorted_nr -sort_volumes -input_type blastdb -dbtype prot
```