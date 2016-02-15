Your Armadillo is pretty smart when it gets to you, but isn't too persnickety. In fact, it accepts all kinds of different configurations! Its [default configuration](https://github.com/Snugug/gulp-armadillo/blob/master/helpers/config/armadillo.js) is the most common one and the one that its [Yeoman generator](https://github.com/Snugug/generator-armadillo) builds out, but you can change it if you'd like.

## Generating a Config File

To get started, you should generate a configuration file for yourself. Armadillo will do this automatically for you if you run `gulp create-config`. This will copy the default configuration in to your project directory as `.armadillo.js` and open it up in your default JavaScript text editor. Save it, and re-run an Armadillo command, and it'll pick up your new configuration!

You'll notice that the configuration file is a JavaScript file that exports a JSON object, and not just JSON. This is because some configuration options need to be Node objects (functions, modules, etc…) and as such it needs to be more complex than simple JSON.

## Different Settings and What They Do

There are five different types configuration that your Armadillo understands: [settings](#settings), [folders](#folders), [assets](#assets), [options](#options), and [tasks](#tasks). Each of these controls a different bit of your Armadillo.

### Settings

Settings control meta things about your Armadillo. The following are available:

* `transformURL` - (**Boolean**) When `true`, file names will be transformed in to pretty URLs (`foo.html` will be transformed in to `foo/index.html`). When `false`, it will not change
* `mergeDefaultConfig` - (**Boolean**) When `true`, your custom config files will be merged with the default config. When `false`, it will not. Be careful setting this to `false`, if anything is missing from your config, Armadillo may break. This will let you only configure the bits of your Armadillo that you need to.

### Folders

Folders are the base paths where different things Armadillo should look for are stored. Each folder has a key and a value, the key being what Armadillo will look for and the value being the folder base. Armadillo automatically includes your [Bower](http://bower.io/) folder, so no need to add that.

* `server` - (**String**) The folder Armadillo will serve your development files out of
* `output` - (**String**) The folder Armadillo will build your production files to
* `pages` - (**String**) The folder Armadillo will look for your [pages](https://github.com/Snugug/gulp-armadillo/wiki/Developing-with-the-Armadillo#pages-folder) in
* `templates` - (**Array** of _Strings_) The folder(s) Armadillo will look for your [templates](https://github.com/Snugug/gulp-armadillo/wiki/Developing-with-the-Armadillo#templates) in
* `sass` - (**String**) The folder Armadillo will look for your Sass files in
* `css` - (**String**) The folder Armadillo will compile your CSS files to
* `javascript` - (**String**) The folder Armadillo will look for your JavaScript files in
* `images` - (**String**) The folder Armadillo will look for your images in
* `videos` - (**String**) The folder Armadillo will look for your videos in
* `fonts` - (**String**) The folder Armadillo will look for your fonts in
* `documents` - (**String**) The folder Armadillo will look for your other documents in

### Assets

Assets are items you want copied around without any of Armadillo's transformations. Images should not be included as they will be handled by Armadillo automatically. Assets should be an **Array** of keys from [folders](#folders).

### Variables

**v2.5+**

Variables are templating variables that will be available to all pages under the `global` namespace in the templates. By default, all environment variables will be available under the `global.env` namespace. All environment variables passed in via flags (`--NODE_ENV=deploy`, for instance) will be available under this environment variable.



### Options

Options control how some of Armadillo's internal tasks behave.

* `deployCommitMessage` - (**String**) String to use when deploying to GitHub Pages using Armadillo's `gulp deploy` command
* `sass` - (**Object**) Options for [gulp-sass](https://www.npmjs.com/package/gulp-sass#options). Will be passed directly in
* `imagemin` - (**Object**) Options for [gulp-imagemin](https://www.npmjs.com/package/gulp-imagemin). Will be passed directly in
* `minifyHTML` - (**Object**) Options for [gulp-minify-html](https://www.npmjs.com/package/gulp-minify-html). Will be passed directly in
* `copy` - (**Array**) Array of **String** that you would like copied around untouched. Either individual files or a [glob](https://github.com/isaacs/node-glob#glob-primer)
* `nunjucks` - (**Object**) Options for [Nunjucks](https://mozilla.github.io/nunjucks/). The following two options are available.
  * `filters` - (**Object**) Custom Nunjucks [filters](https://mozilla.github.io/nunjucks/api.html#custom-filters). Each key is the filter name, value is the filter function
  * `tags` - (**Object**) Custom Nunjucks [tags](https://mozilla.github.io/nunjucks/api.html#custom-tags). Each key is the tag name, value is the tag function

### Tasks

Tasks let you control how the `watch`, `build`, `dist`, `deploy`, and `serve` tasks behave. Except for `watch`, each key corresponds with a step in that task's process and each value is an **Array** of task names to run. The `watch` task consists only of an **Array** of task names to run.

New in **v2.6**, `build`, `dist`, `deploy`, and `serve` can optionally take an array (with single level nested arrays) to define what is run with unlimited groupings. Custom groupings can also be made by creating custom `key`s as is the default.