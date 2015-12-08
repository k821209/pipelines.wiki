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

- dg : deltaG (Gibbs free energy) of the structure (cal/mol)
- dh : deltaH (entropy) of the structure (cal/mol)
- ds : deltaS (enthalpy) of the structure (cal/K*mol)
- tm : Melting temperature of the structure in deg. C

```python
primer3.calcHairpin('CCCCCATCCGATCAGGGGG')
# result : ThermoResult(structure_found=True, tm=34.15, dg=337.09, dh=-36300.00, ds=-118.13)
```

