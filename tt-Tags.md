![tagtypes Documentation](images/tagtypes-docs.png)
***
<p align="center">
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Home">Home</a> |
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Documentation">Documentation</a> | <a href="https://github.com/DanielTamkin/tagtypes/wiki/Config-Files">How to Edit Config Files</a>
</p>
## `tt-tags`
Basically anywhere you can obtain a tag object
this handy little guy can hide the unwanted tag.
Alternatively if you supply a "Separator" parameter, this partial will also act as a replacement to the usual default `{{tags separator=""}}`.

##### Default style files:

*No style files are associated with this partial*

##### Config files:
- `tt-tags.hbs` - Configured to hide the `!other` tag, by default.
Plus this is the place to edit the tag loop you can initiate with supplying a "Separator" parameter.

_[Learn how to edit config files](https://github.com/DanielTamkin/tagtypes/wiki/Config-Files)_

## Syntax

Standard use:
```
{{> "tt-tags"}}
```

Loop through Tags:
```
{{> "tt-tags" separator=" & "}}
```
