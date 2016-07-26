**pipeline visualization**
```sh
snakemake --dag 2> /dev/null | dot -T svg > dag.svg
```