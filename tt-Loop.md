![tagtypes Documentation](images/tagtypes-docs.png)
***
<p align="center">
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Home">Home</a> |
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Documentation">Documentation</a>
</p>
# `tt-loop`
Used to replace the standard loop, can individually style each
Iteration. Only show a post with a particular tag,
or only show the latest Post to be published.

##### Config files:
- `tt-loop-settings.hbs` - Configured for the tag `!tag`

_[Learn how to edit config files here]()_

##### By default the two style files are:
- `tt-loop-default.hbs` - Configured for every normal Iteration
- `tt-loop-other.hbs` - Configured for the `!other` tag.

Standard use:
```handlebars
<section class="site-wrapper">
  {{> "tt-loop"}}
</section>
```
Only Show a Specific Post with a tag you Specify(in this case any post that has "!other")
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
