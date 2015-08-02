![tagtypes Documentation](images/tagtypes-docs.png)
***
<p align="center">
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Home">Home</a> |
  <a href="https://github.com/DanielTamkin/tagtypes/wiki/Documentation">Documentation</a>
</p>

# How do i edit Tagtypes?

Tagtypes is Seporated into four main partials, `tt-post`, ~~'tt-tag`~~, `tt-loop` and `tt-tags`.

All of they're configs are found within the main partial (other then `tt-loop`).

### Adding a tag to a config:
Adding a tag in a config is pretty straight forward. We're going to use `tt-post` as an example. Lets add a new tag, i want a style that wont render any images, `!no-images` sounds like a good tag to give it.

```
{{#has tag="!other"}}
  {{> "tt-post-other"}}
{{else}}
  {{> "tt-post-default"}}
{{/has}}
```

As you can see here, any post that contains the `!other` tag will have a diffrent style file used. Now lets add the `!no-images` tag, this is pretty simple to do.

```
{{#has tag="!other"}}
  {{> "tt-post-other"}}
{{else}}
  {{#has tag="!no-images"}}

  {{/has}}
  {{> "tt-post-default"}}
{{/has}}
```

This asks, "If there's no `!other` tag, could there be a `!no-images` tag?".
 Next lets add a style file to compliment this new tag, create a new file called `tt-post-noimage.hbs`.

 ```
{{#has tag="!other"}}
  {{> "tt-post-other"}}
{{else}}
  {{#has tag="!no-images"}}
    {{> "tt-post-noimage"}}
  {{/has}}
  {{> "tt-post-default"}}
{{/has}}
```

now when you add the `!no-images` tag to a post, Tagtypes will use the style file `tt-post-noimage` to style it, no images! yay!

### Adding a tag to the `tt-loop-settings`
This process is exactly the same way as any other config, just instead of editing the main partial your editing a diffrent one. A bit Obvious to say it but i just want to elevate any confusion.


### A word of caution!

As it is impossible to obtain the whole Post Object from ghost, you may start getting slightly unexpected results unless you think ahead. Lets say you have set "every page ill show two posts", but you have three posts and one of them your ommiting in your `tt-loop`, your going to(depending when the posts were made) only show one post per page. Tricky i know, but until ghost makes it possible to obtain the full unsliced post object, this very annoying bug will exist.
