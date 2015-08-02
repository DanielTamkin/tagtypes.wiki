![tagtypes Documentation](images/tagtypes-docs.png)
***
<p align="center">
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Home">Home</a> |
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Documentation">Documentation</a> | <a href="https://github.com/DanielTamkin/tagtypes/wiki/Config-Files">How to Edit Config Files</a>
</p>
## `tag-*`
Basically [tt-tag](https://github.com/DanielTamkin/tagtypes/wiki/tt-tag) but just a standard feature in Ghost, If you want to style a new tag simple create a file with the tag name you want styled.

_These files are not supplied in tagtypes!_ Since it is just a basic feature in ghost.
##### Config files:
- none, create a new `tag-(tag you want styled).hbs`

_[Learn how to edit config files here](https://github.com/DanielTamkin/tagtypes/wiki/Config-Files)_
##### By default the two style files are:
- not supplied with tagtypes.

## Syntax
##### tag.hbs
``` handlebars
{{!< default}}
{{#tag}}
  {{! style how you wish for all basic tags}}
{{/tag}}
```
##### tag-other.hbs
``` handlebars
{{!< default}}
{{#tag}}
  {{! style how you wish for the "other" tag}}
{{/tag}}
```
