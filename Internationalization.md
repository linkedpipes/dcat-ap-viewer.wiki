[dcat-ap-viewer] supports multiple languages.
Although there are standard ways how to translate/localize application, many of them are not ready to be used in our case.
The reason is that many of the labels are resolved online and are not part of the application e.g. codelists.
This lead to a situation where we have static and dynamic content that needs to be translated.

Overall there are three areas where the translation is needed:
* strings (static text as in i18next)
* labels (for RDF entities like publishers, datasets, etc.)
* URLs (as we do URL path resolution on client site, to minimize server configuration)

## Existing solution: [i18next]

There are standard libraries for React like [react-i18next].
The main disadvantage is their size and a fact that they would still require considerable effort to integrate especially because of the _Language detection_.
There are nice [tutorials](https://www.codeandweb.com/babeledit/tutorials/how-to-translate-your-react-app-with-react-i18next) how to use [react-i18next].

The basic idea behind [react-i18next] is to use Component composition to provide function _t_ in the props, that is responsible for the translation. [Example](https://alligator.io/react/i18n-with-react-and-i18next):
```
function Gator({ gator }) {
  return (
    <I18n>
      {(t) => (
            <div>
              <label>{ t('name.label') }</label>
            </div>
      )}
    </I18n>
  )
}
```

What is the most compelling part of [react-i18next] is the [babel-plugin-i18next-extract](https://github.com/gilbsgilbs/babel-plugin-i18next-extract) that can extract _keys_ from the code, so they can be easily translated.

Another issue is, that we need to know all the translation of URLs up-front so we can decide about the language. This would require custom implementation on top of the [react-i18next].


## Our solution
For the above reasons, we decided to go with a custom implementation of translation inspired by the [react-i18next]. That support not only static content but also dynamic content and URLs.

### Static content

We adopt the use of ```t``` function from [react-i18next] in order to be compatible with [i18next].
The ```t``` function and the current language are managed by the ```language``` module with custom actions and reducer.

### Dynamic content translation
We use function ```tLabel``` to get a label for IRI. The ```labels``` module responsible for the ```tLabel``` function provide the ability to request fetch of IRI's label. If a label is already available it is not fetched.
The module also watches for all incoming data (actions) with the ```jsonld``` property and extract all labels automatically.

The recommended practice is to request labels before they are needed:
```
componentDidMount() {
  this.props.fetchLabels(this.props.keywords.map(item => item.iri))
}
```

### URL translation
As [dcat-ap-viewer] is a Single Page Application (SPA) we need to be able to associate URL path with a given view on the client-side, in order to select view and determine a language. For this reason, we need to have all URL paths in all Languages available at the start of the client application. 

### Translation files
The translation is stored in JSON files named using the following pattern ```translation*.json```. The translation files can be located anywhere in the client and profile directories.
Those files must be of following format
```
{
  "${language}": {
    "url:" {},
    "query": {},
    "string": {}
  }
}
```
Content of those files is extracted and included in the code (in case of ```url``` and ```query``` section) and server on demand (in case of ```string``` section).

## Limitations
We do not support the translation of keywords as it is not supported by DCAT-AP.

[i18next]: <https://www.i18next.com/>
[dcat-ap-viewer]: <https://github.com/linkedpipes/dcat-ap-viewer>
[react-i18next]: <https://react.i18next.com/>
