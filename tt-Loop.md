![tagtypes Documentation](images/tagtypes-docs.png)
***
<p align="center">
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Home">Home</a> |
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Documentation">Documentation</a> | <a href="https://github.com/DanielTamkin/tagtypes/wiki/Config-Files">How to Edit Config Files</a>
</p>
# `tt-loop`
Used to replace the standard loop, individually styling each
Iteration, Only show a post with a particular tag,
or only show the latest Post to be published.
Used anywhere you would usually use the `{{> "loop"}}` partial.

##### Config files:
- `tt-loop-settings.hbs` - Configured for the tag `!other`, by default

_[Learn how to edit the `tt-loop-settings` config file](https://github.com/DanielTamkin/tagtypes/wiki/Config-Files)_

##### By default the two style files are:
- `tt-loop-default.hbs` - Style for every normal Iteration
- `tt-loop-other.hbs` - Style for the `!other` tag.

## Syntax

Standard use:
```handlebars
<section class="site-wrapper">
  {{> "tt-loop"}}
</section>
```
Only Show a Specific Post with a tag you Specify(in this case any post that has "!other"), remove this tag from your config(`tt-loop-settings`).
```handlebars
<section class="site-wrapper">
  {{> "tt-loop" show="!other"}}
</section>
```
Show everything that comes through the loop, other then a certain tag (in this case `!other`).
```handlebars
<section class="site-wrapper">
  {{> "tt-loop" ommit="!other"}}
</section>
```

Show only the latest post:
```handlebars
<section class="site-wrapper">
  {{> "tt-loop" latest="true"}}
</section>
```
