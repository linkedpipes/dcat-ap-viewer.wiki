Below is a configuration that can be used to run dcat-ap-viewer with [dev.nkod.opendata.cz](http://dev.nkod.opendata.cz) as a data source.
```
dcat-ap-viewer:
  version: 2
  port: 8030
  server-static-content: true
  providers:
    - type: proxy
      url: http://dev.nkod.opendata.cz
  client:
    profiles:
      - profile-lkod
      - profile-nkod
    default-language: "cs"
    page-title-default: "Catalog"
    page-title-prefix: ""
    page-title-suffix: ""
    dereference-url-prefix: "https://dev.nkod.opendata.cz/describe/?uri="
    dcat-ap-forms-url: "https://dev.nkod.opendata.cz/formulář/"
```
This example employs the [Proxy Provider](./Provider:-Proxy).