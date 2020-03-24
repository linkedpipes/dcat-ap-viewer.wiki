In order to allow for customization [dcat-ap-viewer] use profiles. The core repository provides implementation of two basic profiles ```NKOD``` and ```LKOD```. The ```NKOD``` is designed to be used by the Czech National Open Data Portal. The ```LKOD``` is designed to be used as a basic template for local catalogues. 

Using a profile is the recommended way how to introduce customization into the [dcat-ap-viewer].

## Introduction into profiles
The idea behind profile can is similar to the "smart/dump components" (Container/Presentational Components). The core provides Container while the profile implements Presentational. While this is not true all the time, the intention is to provide all basic data and functionality in the core and leave details and user-interface to profile.

## Recommended practices for profile development
If there is a chance that a given component may need to be replaced in a different profile, then we recommend not importin it directly but instead use ```register``` and ```getRegisteredElement``` functions to get the component. This allows other profile to substitute components by including different files.

### Fetching labels
Use a custom function that is called from ```componentDidMount``` and ```componentDidUpdate```.

### Internationalization
You can specify your own [translation files](../Internationalization) in your profile. The values in those files override values in the ```client``` directory.

[dcat-ap-viewer]: <https://github.com/linkedpipes/dcat-ap-viewer>
