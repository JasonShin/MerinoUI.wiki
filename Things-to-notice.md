### Development setup and requirements
1. [Yarn](https://yarnpkg.com/en/) is used as package manager. To be consistent with other developers, you must use Yarn.

2. [Eslint](http://eslint.org/) Eslint is used to lint Javascript of the project. We extends [Eslint Standard Config](https://github.com/feross/eslint-config-standard) for base of the linter. Only rule that we've disabled from standard config is Semi-colon rule.

3. [Gulp](http://gulpjs.com/) gulp is used as a task runner of the project. `gulpfile.babel.js` uses ES2016 syntax and you will require **[Nodejs](https://nodejs.org/en/) version higher than 7**.

4. [Browsersync.io](https://browsersync.io/docs/options/#option-snippetOptions) is used to serve and hot-reload development environment. It also enables [time saving cross browser testing](https://browsersync.io/docs).


### Link to customElements API

https://developer.mozilla.org/en-US/docs/Web/Web_Components/Custom_Elements

MerinoUI ecosystem relies on Custom elements API. Please make sure you have full understand of it.

### Flat UI will be initial goal for default theme
http://designmodo.github.io/Flat-UI/
