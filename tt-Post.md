![tagtypes Documentation](images/tagtypes-docs.png)
***
<p align="center">
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Home">Home</a> |
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Documentation">Documentation</a> | <a href="https://github.com/DanielTamkin/tagtypes/wiki/Config-Files">How to Edit Config Files</a>
</p>
## `tt-post`
The core partial for tagtypes, Styles the post based on the tags it has. Placed in `post.hbs`.

##### Config files:
- `tt-post.hbs` - Configured for the `!other` tag, by default

_[Learn how to edit config files here](https://github.com/DanielTamkin/tagtypes/wiki/Config-Files)_

##### By default the two style files are:
- `tt-post-default.hbs` - Style for every normal Post
- `tt-post-other.hbs` - Style for a post containing the `!other` tag.

## Syntax

```
{{> "tt-post"}}
```
