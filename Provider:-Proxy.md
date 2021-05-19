[dcat-ap-viewer] can utilize another instance of [dcat-ap-viewer] as a data source. This allows developers to run local instance and develop the UI with data from another instance. As a result the development environment is closer to the production one.

## Provider
The easiest option how to use data from another instance is to use proxy-provider. 

### Example
The provider has only one configuration field, the URL of the other instance.
```
    - type: proxy
      url: https://dev.nkod.opendata.cz
```

### Configuration
* _url_ - URL of running [dcat-ap-viewer] instance

### Implemented methods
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

[dcat-ap-viewer]: <https://github.com/linkedpipes/dcat-ap-viewer>