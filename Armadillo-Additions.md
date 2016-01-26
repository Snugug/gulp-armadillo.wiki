Armadillo has added a number of additions to Markdown and Nunjucks rendering to make your life happier while using. The following is a list of goodies Armadillo comes with.

## Markdown

Markdown is fantastic, and Armadillo supports all of [GitHub Flavored Markdown](https://help.github.com/articles/github-flavored-markdown/). In addition, the following additions and configuration have been made to enhance Markdown rendering.

### Multimedia Embedding

The Image syntax `![](url)` has been extended to support videos as well, allowing for easy multimedia embedding. Adding in the optional [title](https://daringfireball.net/projects/markdown/syntax#img) attribute will create a wrapping `<div>` with a class of `video--{{title}}`. This will allow you to do things like create [intrinsic ratios](https://github.com/at-import/toolkit#intrinsic-ratios) for embedded videos.

If the URL included is from [YouTube](https://www.youtube.com/) or [Vimeo](https://vimeo.com/), video embeds will automatically be generated. If an `.mp4` or a a `.webm` is included, `<video>` tags with proper sources will be added. If you have identically named `.mp4` and `.webm` files, it will find them and write your `<source>`s appropriately.

```markdown
![Never Gonna Give You Up](https://www.youtube.com/watch?v=dQw4w9WgXcQ '16x9')
<!-- Output
<div class="video--16x9">
  <iframe width="560" height="315" src="//.www.youtube.com/embed/dQw4w9WgXcQ" frameborder="0" allowfullscreen></iframe>
</div>
-->
```

### Markdown Rendering Options

All of GitHub flavored markdown, as well as smart typographic punctuation (like quotes and dashed) are automatically rendered.

## Nunjucks

Armadillo supplies some custom [Nunjucks Filters](https://mozilla.github.io/nunjucks/api.html#custom-filters) and some default variables to help make your output _awesome_

### Filters

The following filters are available.

#### Attributes

The `attributes` filter will read a in a file path passed in (relative to your Gulpfile) and return a JSON representation of that file's [front matter](http://jekyllrb.com/docs/frontmatter/). Useful to use with [`set`](https://mozilla.github.io/nunjucks/templating.html#set) in a loop to get and use a file's attributes. You can also pass in the name of a specific attribute you'd like and it will return just that. 

```handlebars
{{ foo/bar.html|attributes }}
<!-- {title: 'Bar', template: '_layout.html'} -->
```

```handlebars
{{ foo/bar.html|attributes('title') }}
<!-- 'Bar' -->
```

#### Body

The `body` filter will read a in a file path passed in (relative to your Gulpfile) and return the raw (not rendered) content of the file, with that file's front matter removed.

```handlebars
<!-- <h1>Hello World, from {{file}}</h1> --> <!--(raw)-->

{{ foo/bar.html|body }}
<!-- <h1>Hello World, from {{file}}</h1> --> <!--(output)-->
```

#### Render

The `render` filter will read a in a file path passed in (relative to your Gulpfile) and return the rendered file (either HTML or Markdown) with the front matter removed. Should be used with the [`safe`](https://mozilla.github.io/nunjucks/templating.html#autoescaping) filter to ensure the HTML is rendered.

```handlebars
<!-- <h1>Hello World, from {{file}}</h1> --> <!--(raw)-->

{{ foo/bar.html|render|safe }}
<!-- <h1>Hello World, from Bar</h1> --> <!--(output)-->
```

#### Markdown

The `markdown` filter will render the contents passed in using the same [Markdown](#markdown) rendering engine that is used to render pages. Should be used with the [`safe`](https://mozilla.github.io/nunjucks/templating.html#autoescaping) filter to ensure the HTML is rendered.

```handlebars
{{ 'I _love_ **markdown**'|markdown|safe }}
<!-- <p>I <em>love</em> <strong>markdown</strong> -->
```

#### Date

The `date` filter will render the contents passed in to it using the provided [dateformat](https://www.npmjs.com/package/dateformat) mask.

```handlebars
{{ 1451056382324|date('YYYY') }}
<!-- 2015 -->
```

### Variables

The following variables are available.

#### Today

The `today` variable will provide you with current UNIX timestamp at compile time

#### Stats

The `stats` variable will provide you with the Node [stats](https://nodejs.org/api/fs.html#fs_class_fs_stats) output for the page being rendered.


## Front Matter

Armadillo provides [front matter](http://jekyllrb.com/docs/frontmatter/) as a way of passing variables in to the page you're working on. There are, however, some special front matter variables that you can pass in that will generate unique variables out the other side.

### Listing

The `listing` attribute will generate recursive lists of files (their [stats](https://nodejs.org/api/fs.html#fs_class_fs_stats) info, plus final relative path and front matter) in a provided folder. There are multiple configuration options, the only required one is `folders`. Results are placed in the `listing` variable for you to use.

* `folders` - (**Array** _Required_) Listing of folders to walk. Each set of results will be placed in `listing.{{folder}}` with the `{{folder}}` being the [basename](https://nodejs.org/api/path.html#path_path_basename_p_ext) of that folder. In the example below, you will have `listing.bar` and `listing.baz`
* `sort` - (**created/modified/published/updated**) One of the provided options. Will sort the listing of files based on one of the provided sorting methods. Not including will default to **alphabetical** sort.
* `reverse` - (**Boolean**) Whether to reverse the list of files or not.
* `ignore` - (**Array of Objects**) Files to ignore based on given frontmatter attribute (_v2.4+_). Object should have the following keys:
  * `attribute` - (**String** _Required_) Name of attribute being looked for.
  * `operator` - (**has/missing/is/is not/gt/lt/gte/lte** _Required_) One of the provided options. `has` will ignore if attribute is present, `missing` will ignore if attribute is not present, `is` will ignore if attribute's value equals _value_, `is not` will ignore if attribute's value does not equal _value_, `gt` will ignore if attribute's value is greater than _value_, `lt` will ignore if attribute's value is less than _value_, `gte` will ignore if attribute's value is greater than or equal to _value_, and `lte` will ignore if attribute's value is less than or equal to _value_.
  * `value` - (**Mixed**) The _value_ looked for by _operator_. _Required_ if _operator_ is not `has` or `missing`.

```yaml
listing:
  folders:
    - bar
    - baz
  sort: published
  reverse: true
  ignore:
    - attribute: draft
      operator: is
      value: true
```