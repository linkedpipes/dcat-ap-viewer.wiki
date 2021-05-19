[dcat-ap-viewer] can use so-called _Providers_ to consume data from different data sources. 
As of now, the following providers are supported:
* [Solr provider]
* [CouchDB provider]
* [SPARQL endpoint provider]
* [Proxy provider]

The providers together provide implementations of the following methods:
* _v1-info_
* _v2-dataset-list_
* _v2-dataset-facet_
* _v2-dataset-item_
* _v2-dataset-typeahead_
* _v2-distribution-item_
* _v2-publisher-list_
* _v2-keyword-list_
* _v2-label-item_
* _v2-init-data_
* _v2-quality-dataset_
* _v2-quality-distribution_
* _v2-quality-publishers_
* _v2-catalog-list_

Not all methods are implemented by all providers, while some methods are implemented by multiple providers. See the provider's details for more information.

Providers are configured in the configuration. Example:
```
  providers:
    - type: solr
      url: http://localhost:8983/solr/dcat-ap-viewer
      default-language: cs
      languages:
        - cs
    - type: couchdb
      url: http://127.0.0.1:5984
      default-language: cs
    - type: sparql
      url: https://localhost/sparql
      filter:
        - v2-quality-dataset
        - v2-quality-distribution
        - v2-quality-publishers
```

In this example, three providers are used: [solr provider], [couchdb provider] and [SPARQL endpoint provider]. Providers defined later override providers defined before. For example, both [couchdb provider] and [SPARQL endpoint provider] provide an implementation of _v2-dataset-item_ method, in this situation the second provider would override implementation from the first one. While this behaviour may not be intended user can filter methods that are used from the given provider. In the example above, only _v2-quality-dataset_, _v2-quality-distribution_, and _v2-quality-publishers_ methods are used from [SPARQL endpoint provider].

[dcat-ap-viewer]: <https://github.com/linkedpipes/dcat-ap-viewer>
[Solr provider]: <./Provider:-Solr>
[CouchDB provider]: <./Provider:-CouchDB>
[SPARQL endpoint provider]: <./Provider:-SPARQL-Endpoint>
[Proxy provider]: <./Provider: Proxy>