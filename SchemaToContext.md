# Converting JSON Schema to JSON-LD

[bioCADDIE Working Group 3](https://biocaddie.org/group/working-group/working-group-3-descriptive-metadata-datasets) is developing a set of [JSON Schema definitions](https://github.com/biocaddie/WG3-MetadataSpecifications/tree/master/json-schemas).  Our goal is to use this tag suite to extract as much information as is possible for the purpose of transforming external metadata into bioCaddie compatible RDF.

The ```schema_to_context``` script converts JSON Schema(s) to JSON-LD contexts.

## Downloading ```schema_to_context```
```schema_to_context``` is a [python 3](https://www.python.org/) script that is a part of the [crDDI dbgap toolset](https://github.com/crDDI/dbgap). It can be downloaded by either:
``` bash
> git clone https://github.com/crDDI/dbgap
> python setup.py install
```

