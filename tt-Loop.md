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

style files: `tt-loop-*.hbs`

config files:

used in: Anywhere you would usually put `{{> "loop"}}`
```
{{> "tt-loop"}}
```
_Styles each post determined by tag_
```
{{> "tt-loop" omit="!other"}}
```
_Shows only posts that contain a certain tag, in this case "!other"_
```
{{> "tt-loop" latest="true"}}
```
_Displays the latest post just like [TrentWalton's front page](trentwalton.com)_
