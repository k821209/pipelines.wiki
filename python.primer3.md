```python
import primer3
c = primer3.bindings.designPrimers(
    {
        'SEQUENCE_ID': 'MH1000',
        'SEQUENCE_TEMPLATE': seq,
    },
    {
        'PRIMER_OPT_SIZE': 20,
        'PRIMER_PICK_ANYWAY':1,
        'PRIMER_MIN_SIZE': 18,
        'PRIMER_MAX_SIZE': 25,
        'PRIMER_TASK' : 'pick_cloning_primers'

    })
```