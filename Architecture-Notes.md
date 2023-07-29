## Front End

See: **[Getting started frontend documentation](https://github.com/okTurtles/group-income-simple/blob/master/docs/Getting-Started-frontend.md)**

#### CSS related

- https://github.com/j5bot/bulma-attribute-selectors
- See also very bottom of this page for Flexbox related stuff

## Outdated (but potentially still useful) stuff follows:

#### Folder structure

We're placing the actual "Group Income (Simple Edition)" app under `frontend/simple/`. This is where the real work is taking place.

The stuff in `frontend/` (above `frontend/simple/`), is mostly ignored for now, and it could be anything really. It should be considered a "totally separate website/project" that represents the main homepage of `groupincome.org` (a [separate github repo altogether](https://github.com/okTurtles/groupincome.org), and currently they do not match).

For now, the browserify/webpack stuff is applied only to what's in `frontend/simple/`, and the stuff in there *should not* use nginx SSI (server-side includes). Instead it should use EJS's `<%- include %>` syntax to include things like headers/footers.

#### Dev stuff

Written in JavaScript ES7 (for `async`/`await`; no callbacks!), converted with [Babel](https://babeljs.io/).

Uses [Vue.js](http://vuejs.org/) ~~and (possibly) [Cycle.js](http://cycle.js.org/) frameworks.~~

Vue.js Resources:

- http://blog.evanyou.me/2015/10/25/vuejs-re-introduction/
- http://vuejs.org/guide/comparison.html
- http://vuejs.org/guide/application.html (contains notes on Babel + building with Webpack/Browserify)
- [vue-rx](https://github.com/vuejs/vue-rx) **might make Cycle.js irrelevant** (need to figure this out)
- http://vuejs.org/guide/plugins.html
- https://github.com/vuejs/awesome-vue (massive collection of plugins and example apps built with Vue)
- [forum show & tell](http://forum.vuejs.org/category/15/show-tell) — might contain goodies not listed in awesome-vue
- **[security issues with prior versions](https://code.google.com/p/mustache-security/wiki/VueJS)**
- **[Vue TodoMVC — excellent example of .html integration!](https://github.com/vuejs/vue/blob/dev/examples/todomvc/index.html)

Cycle.js Resources:

- !! https://glebbahmutov.com/draw-cycle/
- https://medium.com/@fkrautwald/plug-and-play-all-your-observable-streams-with-cycle-js-e543fc287872
- http://staltz.com/why-react-redux-is-an-inferior-paradigm.html
- https://github.com/vic/awesome-cyclejs
- https://github.com/cyclejs/cycle-time-travel

Alternatively, we could go full [Elm](http://elm-lang.org/), but that seems a bit overkill and (at the moment) would hurt us more than it would help.

#### Build system

Although Browserify seems to have [some advantages as far as Node compatibility goes](https://mattdesl.svbtle.com/browserify-vs-webpack), Webpack seems to be winning people's favor [[1](https://medium.com/@housecor/browserify-vs-webpack-b3d7ca08a0a9) [2](https://stackoverflow.com/questions/23605099/should-i-use-browserify-or-webpack-for-lazy-loading-of-dependancies-in-angular-1) [3](http://soledadpenades.com/2015/02/20/webpack-vs-browserify/) [4](https://medium.com/@dmikeyanderson/webpack-vs-browserify-by-the-numbers-c5472ba305c)]. Since Webpack doesn't seem to have any *major* downsides, has received praise from various folks, doesn't require grunt/gulp, and because [Vue.js recommends it](http://vuejs.org/guide/application.html).

EDIT: However, Webpack is turning out to be a real PITA for using with multiple `.html` files, so we might go with browserify after all. [This article explains the general problem.](https://caurea.org/2015/09/16/webpack-is-not-a-static-site-generator.html)

#### Why we went with browserify

- webpack discourages use of grunt, pushes itself as "all-in-one system" but doesn't deliver as nicely as grunt+browserify
- backwards .html support: https://caurea.org/2015/09/16/webpack-is-not-a-static-site-generator.html
- browserify allows simple use of `require`: https://mattdesl.svbtle.com/browserify-vs-webpack
- see also: https://github.com/vuejs/vuejs.org/issues/252

**To explore**

- [browserify handbook](https://github.com/substack/browserify-handbook) (plus [mole](https://caurea.org/2015/09/16/webpack-is-not-a-static-site-generator.html))
- http://roots.cx/

Webpack + Babel + Vue resources:

- https://github.com/petehunt/webpack-howto
- http://vuejs.org/guide/application.html
- https://webpack.github.io/docs/list-of-tutorials.html
- [`vue-loader` basic tutorial](https://vuejs.github.io/vue-loader/start/tutorial.html) - **essential!**
- [`vue-loader` docs: hot reloading, ES2015 and Babel](https://vuejs.github.io/vue-loader/features/hot-reload.html)
- [excellent Vue + Webpack tutorial](http://skyronic.com/2015/12/28/vue-project-scratch/)
- [Webpack and Babel tutorial](http://blog.xebia.com/unlocking-es2015-features-with-webpack-and-babel/)
- [Beginner's Webpack Tutorial](https://github.com/AriaFallah/WebpackTutorial/tree/master/part1) — **great!**
- [What to `npm install`](https://babeljs.io/docs/setup/#webpack)
- [`babel-loader` info for Webpack](https://github.com/babel/babel-loader)
- [Webpack dev server docs](https://webpack.github.io/docs/webpack-dev-server.html) **(includes tips on how to [combine with an API backend server](https://webpack.github.io/docs/webpack-dev-server.html#combining-with-an-existing-server))**
- [Electron + Vue + Webpack](https://github.com/bradstewart/electron-boilerplate-vue)
- [Webpack examples](https://webpack.github.io/docs/examples.html), including [Webpack for normal people AKA Webpack with multiple entry points](https://github.com/webpack/webpack/tree/master/examples/multiple-entry-points)
- [Webpack path rewriter (to public paths)](https://github.com/skozin/webpack-path-rewriter) + [webpack html gen](https://github.com/unbroken-dome/indexhtml-webpack-plugin)
- [Webpack + Grunt](https://webpack.github.io/docs/usage-with-grunt.html)
- [Vue.js + Webpack + Gulp + Vue Loader](https://github.com/rodzzlessa24/vue-webgulp) "It is something similar to the Vuejs [Vue loader example](https://github.com/vuejs/vue-loader-example/) but it uses Gulp."

Avoiding [`vue-router`](https://github.com/vuejs/vue-router) AKA using multiple .html files:

- https://github.com/bbrewer97202/webpack-multipage-starter
- !! https://github.com/markdalgleish/static-site-generator-webpack-plugin
- [Tutorial for using above StaticSiteGeneratorPlugin](http://jxnblk.com/writing/posts/static-site-generation-with-react-and-webpack/)
- [Block by the author of StaticSiteGeneratorPlugin](http://www.qimingweng.com/writing/webpack-static-render)

Sharing resources across app + .html files:

- [CommonChunks Plugin tutorial](http://jonathancreamer.com/advanced-webpack-part-1-the-commonschunk-plugin/)
- [exposing globals, importing `node_modules` etc.](https://medium.com/@dtothefp/why-can-t-anyone-write-a-simple-webpack-tutorial-d0b075db35ed)
- [Multi-entry points](https://webpack.github.io/docs/optimization.html)

#### Testing

- Backend tests are currently being done directly in Mocha
- Frontend tests can use [Nightmare](http://www.nightmarejs.org/) and/or [Karma](https://karma-runner.github.io) (which the `vue-cli` webpack demo gives an example of)

#### Misc. Useful Things

- [Flexboxfroggy!](http://flexboxfroggy.com) - Fastest way to learn Flexbox!
- [What IS Flexbox?](http://spaceninja.com/2015/08/24/what-is-flexbox/)
- [Flexbox](http://tympanus.net/codrops/css_reference/flexbox/) (moar [flexbox](https://philipwalton.github.io/solved-by-flexbox/))
- [Flexbox + Vue](https://github.com/ericmcdaniel/vue-panel)
- [Bulma!](http://bulma.io/) - Lightweight modern CSS framework that uses Flexbox (great alt. to bootstrap!)
- [Flexbox is entirely logical (almost)](https://paulrobertlloyd.com/2016/03/logical_flexbox)
- [`react-fatigue-dev` by @tj](https://github.com/tj/react-fatigue-dev)

### Image storage hack

![federation-wiki](https://github.com/okTurtles/group-income/assets/138706/b5d98a05-aafe-47e0-8915-ec629e9a3063)

