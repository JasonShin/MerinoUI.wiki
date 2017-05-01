### Development environment
1. [Yarn](https://yarnpkg.com/en/) is used as package manager. To be consistent with other developers, you must use Yarn.

2. [Eslint](http://eslint.org/) Eslint is used to lint Javascript of the project. We extends [Eslint Standard Config](https://github.com/feross/eslint-config-standard) for base of the linter. Only rule that we've disabled from standard config is Semi-colon rule.

3. [Gulp](http://gulpjs.com/) gulp is used as a task runner of the project. `gulpfile.babel.js` uses ES2016 syntax and you will require **[Nodejs](https://nodejs.org/en/) version higher than 7**.

4. [Browsersync.io](https://browsersync.io/docs/options/#option-snippetOptions) is used to serve and hot-reload development environment. It also enables [time saving cross browser testing](https://browsersync.io/docs).

### Development environment setup

```
git clone https://github.com/JasonShin/MerinoUI.git
npm install -g yarn // or install it natively
yarn install
yarn add global eslint
yarn dev // serves development environment
yarn lint // lints all JS and SCSS files
```

### Styling

All stylings are done using SCSS + Postcss processors. SCSS stylesheets are located under score/styles and Browsersync will pick up any file changes and compile SCSS to CSS into ``` dist ``` folder. 

Postcss processors
1. [Rucksack](https://simplaio.github.io/rucksack/)

### Styling -> Theming

Put descriptions about it.

### Link to customElements API

https://developer.mozilla.org/en-US/docs/Web/Web_Components/Custom_Elements

Useful Tutorials:
https://www.html5rocks.com/en/tutorials/webcomponents/customelements/

MerinoUI ecosystem relies on Custom elements API. Please make sure you have full understand of it.

### Flat UI will be initial goal for default theme
http://designmodo.github.io/Flat-UI/
