[dcat-ap-viewer] can utilize [Apache Solr] as one of the main source indexing services used to search for datasets.

## Requirements
We decided that we want every search to use all languages at once, but show the results in the language of UI.
There are two main reasons:
 * We do not plan to use machine translation, so most of the languages will not have labels/description in all languages.
 * User should be able to find a dataset using dataset's name even if the name is in a different language then the UI.
 * Major web search services also allow searching in all languages not only the language of the UI.

A major drawback is a lack of explainability. For example, user may search for ```dum``` and get a dataset about housing. 
While this result is correct it may not be clear without the knowledge of both languages. As of now, we have no solution for this issue and we may need to address it in the future.

## Multilingual search
As [dcat-ap-viewer] supports multiple languages, we to use need multilingual search in [Apache Solr].
[Solr in action](https://www.amazon.com/Solr-Action-Trey-Grainger/dp/1617291021) mentions three main approaches that can be used:
* using separate fields
* using multiple cores
* using a single field

The white paper [Optimizing Multilingual Search With Solr](http://www.basistech.com/whitepapers/Optimizing-Multilingual-Search-With-Solr.pdf) from 2015 describe similar possibilities.
It offers details on how to use each method and comment that using a *single field* based approach may require a little bit more complicated setup. 

It also states that the main disadvantage of *separate fields* based solution is the degrading performance as the number of language increases. We do not consider this to be an issue as of now. The main advantage of the *separate fields* is easy setup and use.
For the aforementioned reasons, we decided to choose the *separate fields* based solution.

[dcat-ap-viewer]: <https://github.com/linkedpipes/dcat-ap-viewer>
[Apache Solr]: <http://lucene.apache.org/solr/>