This is a simple guide how to organize your CSS codebase. cto [@_georgemoller](https://twitter.com/_georgemoller/status/1499416120004157443)

### Folder Structure
```
css
|-- base
|   |-- reset.css
|   '-- typography.css
|
|-- components
|   |-- button.css
|   '-- dropdown.css
|
|-- layout
|   |-- navigation.css
|   |-- header.css
|   '-- sidebar.css
|
|-- utils
|   |-- variables.css
|   '-- utilities.css
|
|-- vendors
|   '-- bootstrap.min.css
|
|-- pages
|   |-- login.css
|   '-- contact.css
|
'-- main.css
```

### Description
- `base` Folder
  - Here you find a reset/normalize file and some typographic styles.
- `layout` Folder
  - This folder have stylesheets for the main reusable parts of the site (header, footer, navigation, sidebar...)
- `utils` Folder
  - This folder gathers all the variables and utility classes
- `vendors` Folder
  - This folder holds all the CSS files from external libraries and frameworks like Bootstrap, Foundation, etc.
  - Putting those aside in the same folder is a good way to say "Hey, this is not from me."
- `pages` Folder
  - If you have page-specific styles, this is where they live.
- `main.css`
  - Here is where you import all of the before mentioned files