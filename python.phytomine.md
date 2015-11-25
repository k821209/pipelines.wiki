**module**
```python
from intermine.webservice import Service
service = Service("http://phytozome.jgi.doe.gov/phytomine/service")
```
**pep ret**
```python
def get_pep(name):
    template = service.get_template('Transcript_peptide_sequence')
    rows = template.rows(
        A = {"op": "=", "value": name}
        )
    for row in rows:
        return row["sequence.residues"]
```
**cds ret**
```python
def get_cds(name):
    template = service.get_template('Transcript_CDS_sequence')
    rows = template.rows(
        A = {"op": "=", "value": name}
        )
    for row in rows:
        return row["CDSs.sequence.residues"]
```
