Jekyll theme for my blog forked from [sakura-jekyll](https://github.com/oxalorg/sakura-jekyll). It's based on the minimal css framework: [sakura](https://github.com/oxalorg/sakura)

- Uses CSSs on CDN.
- Add decoration to `<a>` elements for legibility.
- Dark mode available.
- Datetime is shown in ISO8601 format.
- Tags and Categories are available through [jekyll-archives](https://github.com/jekyll/jekyll-archives) plugin. __And now they are sorted!__
- Uses the latest `normalize.css` from official CDN.
- Adjust `margin` in nested list.
- Remove unnecessary whitespace.
- Correct links when site.baseurl is set.
- Syntax highlighting
- Rendering mathematical notation with MathML
- Using Giscus

## Local Build

Syntax highlighting CSS is generated at build time and is not committed. Generate it once before `jekyll serve`:

```sh
bundle install
bundle exec rougify style github.light > assets/css/syntax.css
bundle exec rougify style github.dark  > assets/css/syntax-dark.css
bundle exec jekyll serve
```

`kramdown-math-katex` needs a JavaScript runtime (e.g. Node.js) for local builds.

## Build with Github Actions

Sites based on this theme can be built automatically with github actions. Refer to [this link](https://jekyllrb.com/docs/continuous-integration/github-actions/#setting-up-the-action).

## Demo

[Now you can take a look at the demo here.](https://squeuei.github.io/sakura-jekyll-modified/)
