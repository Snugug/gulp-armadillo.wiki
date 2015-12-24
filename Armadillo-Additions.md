Armadillo has added a number of additions to Markdown and Nunjucks rendering to make your life happier while using. The following is a list of goodies Armadillo comes with.

## Markdown

Markdown is fantastic, and Armadillo supports all of [GitHub Flavored Markdown](https://help.github.com/articles/github-flavored-markdown/). In addition, the following additions and configuration have been made to enhance Markdown rendering.

### Multimedia Embedding

The Image syntax `![](url)` has been extended to support videos as well, allowing for easy multimedia embedding. Adding in the optional [title](https://daringfireball.net/projects/markdown/syntax#img) attribute will create a wrapping `<div>` with a class of `video--{{title}}`. This will allow you to do things like create [intrinsic ratios](https://github.com/at-import/toolkit#intrinsic-ratios) for embedded videos.

If the URL included is from [YouTube](https://www.youtube.com/) or [Vimeo](https://vimeo.com/), video embeds will automatically be generated. If an `.mp4` or a a `.webm` is included, `<video>` tags with proper sources will be added. If you have identically named `.mp4` and `.webm` files, it will find them and write your `<source>`s appropriately.

### Markdown Rendering Options

All of GitHub flavored markdown, as well as smart typographic punctuation (like quotes and dashed) are automatically rendered.

## Nunjucks

Armadillo supplies some custom [Nunjucks Filters](https://mozilla.github.io/nunjucks/api.html#custom-filters) to help make your output _awesome_

### Attributes

The `attributes` filter will read a in a file path passed in (relative to your Gulpfile) and return a JSON representation of that file's [front matter](http://jekyllrb.com/docs/frontmatter/).

```handlebars
{{ foo/bar.html|attributes }}
```

### Markdown

The `markdown` filter will render the contents passed in using the same [Markdown](#markdown) rendering engine that is used to render pages.

```handlebars
{{ 'I _love_ **markdown**'|markdown }}
```