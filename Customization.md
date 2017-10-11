## Custom footer
Set option ```footer_file_path``` in your configuration file to path to file with the footer component. The path is relative to the project root. For example the setting may look like this:
```
# Path to custom footer, see wiki page.
footer_file_path = custom-footer.jsx
```

Now we need to create the footer file. If you use the example setting create ```custom-footer.jsx``` file in the project root. The file must contain export React component named ```Footer```. 

A footer with TODO text can be defined as:
```
import React from "react";

export const Footer = () => (
    <footer>
        TODO
    </footer>
);
```
The file use React and JSX. If you plan to use pure HTML just change ```class``` property to ```className``` property and put your HTML instead of the TODO and it should work just fine

