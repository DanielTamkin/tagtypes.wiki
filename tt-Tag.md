![tagtypes Documentation](images/tagtypes-docs.png)
***
<p align="center">
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Home">Home</a> |
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Documentation">Documentation</a> | <a href="https://github.com/DanielTamkin/tagtypes/wiki/Config-Files">How to Edit Config Files</a>
</p>
## `tt-tag`
_Depreciated,_ Heres why: Ghost doesn't allow the `#has` helper to process arguments. **BUT** dont worry! there is a fix, instead of writing the config file, simply create a new `tag.hbs` to reflect the tag you want styled. so if you want to style `!other` tag, making `tag-other.hbs` will do the trick. [Checkout the issue for some more clarity](https://github.com/DanielTamkin/tagtypes/issues/1).

This set of partials has been removed, but this doc will remain just on the off chance that in the future Ghost updates the `#has` helper.

---
~~Works exactly the same as [tt-post](https://github.com/DanielTamkin/tagtypes/wiki/tt-Post) does, only for tags.
It'll Style the tag depending on the tag it represents. Used in `tag.hbs`.~~

##### Config files:
- ~~`tt-tag.hbs` - Configured for the `!other` tag, by default~~

_[Learn how to edit config files here](https://github.com/DanielTamkin/tagtypes/wiki/Config-Files)_
##### By default the two style files are:
- ~~`tt-tag-default.hbs`~~
- ~~`tt-tag-other.hbs`~~

## Syntax

```
{{> "tt-tag"}}
```
