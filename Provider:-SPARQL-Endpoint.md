As [dcat-ap-viewer] client consume JSON-LD it can easily use SPARQL endpoint with predefined set of queries as a data source. However, in practice, the queries related to indexing would be complex and evaluation of a query may be slow. For those reasons, a SPARQL Endpoint data source should be used carefully.

## Provider
The sparql provider allows [dcat-ap-viewer] to use [Apache Solr] as a data source.

### Example
The example below configures sparql provider to use SPARQL endpoint running on localhost.
Although the sparql provider can be used to obtain data about datasets and distributions, it may not be optimal due to endpoint performance/stability. For this reason, we select only some of the implemented methods: ```v2-quality-dataset```, ```v2-quality-distribution```, and ```v2-quality-publishers```.

```
    - type: sparql
      url: http://localhost/sparql
      filter:
        - v2-quality-dataset
        - v2-quality-distribution
        - v2-quality-publishers
```

### Configuration
* _url_ - URL of the SPARQL endpoint.
* _dataset-per-graph_ - If true each dataset is in it's own graph.

### Implemented methods
* _v2-dataset-item_
* _v2-distribution-item_
* _v2-quality-publishers_
* _v2-quality-dataset_
* _v2-quality-distribution_
* _v2-quality-publisher_

[dcat-ap-viewer]: <https://github.com/linkedpipes/dcat-ap-viewer>