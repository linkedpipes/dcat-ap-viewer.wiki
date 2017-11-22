By default Solr does consider accented characters to be different to respective non-accented characters, ie. "š" is not same character as "s". Considering these characters to be same may improve user experience as user can search for "cisleniky" as well as "číselníky" and get the intended query result.

One way to tackle this issue is to use ```solr.ASCIIFoldingFilterFactory``` filter. This filter replace accented characters with their non-accented characters versions. 

**First step**:

At first we need to to define a new ```field-type``` with the aforementioned filter. 
This can be done using command (adjust Solr port and schema name if necessary):
```shell
curl http://localhost:8983/solr/dcat-ap-viewer/schema -X POST -H 'Content-type:application/json' --data-binary '{
    "add-field-type" : {
        "name" : "ascii_string",
        "class" : "solr.TextField",
        "positionIncrementGap" : "100",
        "analyzer" : {
            "tokenizer" : { "class" : "solr.StandardTokenizerFactory" },
            "filters" : [
                { "class" : "solr.LowerCaseFilterFactory" },
                { 
                    "class" : "solr.ASCIIFoldingFilterFactory",
                    "preserveOriginal" : "false" 
                }
            ]
        }
    }
}'
```

**Second step**:

If the Solr schema was not yet prepared (using the command from README.MD file) the following command can be used to do so (adjust Solr port and schema name if necessary):
```shell
curl http://localhost:8983/solr/dcat-ap-viewer/schema -X POST -H 'Content-type:application/json' --data-binary '{
    "add-field" : { "name" : "iri", "type" : "string" , "indexed" : false },
    "add-field" : { "name" : "modified", "type" : "tdate", "docValues" : true },
    "add-field" : { "name" : "issued", "type" : "tdate", "docValues" : true },
    "add-field" : { "name" : "accrualPeriodicity", "type" : "string" },
    "add-field" : { "name" : "description", "type" : "string" },
    "add-field" : { "name" : "publisher", "type" : "string" , "indexed" : false },
    "add-field" : { "name" : "publisherName", "type" : "string" },
    "add-field" : { "name" : "title", "type" : "string" },
    "add-field" : { "name" : "format", "type" : "strings", "indexed" : false },
    "add-field" : { "name" : "formatName", "type" : "strings" },
    "add-field" : { "name" : "license", "type" : "strings", "indexed" : false },
    "add-field" : { "name" : "keyword", "type" : "string", "multiValued": true },
    "replace-field" : { "name": "_text_", "type" : "ascii_string", "multiValued" : true, "indexed" : true, "stored" : false },
    "add-copy-field" : { "source" : "description", "dest" : "_text_" },
    "add-copy-field" : { "source" : "title", "dest" : "_text_" },
    "add-copy-field" : { "source" : "keyword", "dest" : "_text_" }    
}'
```

If the Solr schema has already been initialized it can be altered using following command (adjust Solr port and schema name if necessary):
```shell
curl http://localhost:8983/solr/dcat-ap-viewer/schema -X POST -H 'Content-type:application/json' --data-binary '{
    "replace-field" : { "name": "_text_", "type" : "ascii_string", "multiValued" : true, "indexed" : true, "stored" : false }
}'
```

In such case however all the data need to be re-indexed (delete all, upload all). The data can be deleted using command (adjust Solr port and schema name if necessary):
```shell
curl -X POST -H "Content-Type: application/json" "http://localhost:8983/solr/dcat-ap-viewer/update?stream.body=<delete><query>*:*</query></delete>&commit=true"
```