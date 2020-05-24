# Code Standards

## Editor

**Some of the available editors**

- [Visual Studio Code](https://code.visualstudio.com/)
- [Sublime](https://www.sublimetext.com/)
- [Atom](https://atom.io/)
- [Brackets](http://brackets.io/)

### Visual Studio Code

- Open-source
- Built-in Git
- Large library of extensions
- Supports large amount of programming languages

### Sublime

- Lightning fast search/shortcuts
- Split Editing
- Fully customizable
- Multi-Line select and editing

### Atom

- Integrated Git and GitHub
- Browse the file system
- Code folding
- Highly theme-able
- Multiple panes

### Brackets

- Live preview
- JavaScript refactoring
- Git integration
- Massive extension library

## Which editor I will be using

I will be using Visual Studio Code for project tech. It has a large number of extensions to fully customize your coding experience. I have worked with the editor in the past and didn't have any problems. The support for many coding languages is also great so I can use it for other projects coding-related projects.

## Extensions

These are some of the extensions I will be using during the project

- [File Utils](https://marketplace.visualstudio.com/items?itemName=sleistner.vscode-fileutils)

- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

- [Highlight Matching Tag](https://marketplace.visualstudio.com/items?itemName=vincaslt.highlight-matching-tag)

- [Bookmarks](https://marketplace.visualstudio.com/items?itemName=alefragnani.Bookmarks)

- [vscode-icons](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons)

- [EJS language support](https://marketplace.visualstudio.com/items?itemName=DigitalBrainstem.javascript-ejs-support)

- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

## Linters

### What is Linting?

A linter is a tool that analyzes source code to flag programmatic and stylistic errors. It will give an error when code is not written consistently. This way it enforces the users to write code the same way for an entire project.

There are multiple Linters out there some of which

- [JSHint](https://jshint.com/about/)
- [JSCS](https://www.npmjs.com/package/jscs)
- [ESLint](https://eslint.org/)

I will be using ESLint. It looks highly customizable and will perfectly fit my needs. It has templates for existing code standards from Google and Airbnb, but you can also create your own. I will be using the code standards from Google with some small tweaks, so it better fits my needs.

### Difference between syntax and stylistic errors

- A syntax error is an error in the source code of a program. Computer programs follow a strict syntax to compile correctly. If anything is wrong in this syntax, the program can't compile and won't run.

* A stylistic error isn't an error, they are used to keep your code in the right shape and readable. For example the usage of single or double quotes in a project. With stylistic error your code will still work, but it can be hard to read.

### Why use a Linter?

The benefit of using a Linter in a project is that all the code will be consistent and easy to read. Not everyone codes in the same way, so a project might become a syntactic mess if you don't use a Linter. For example:

**Person 1:**

```js
Function addShrimp(str) {
    return str += "🦐";
}
```

This person uses double quotes around strings and not arrow functions

**Person 2:**

```js
addShrimp = (str) => {
  return (str += '🦐');
};
```

This person uses single quotes and arrow funtions

## NPM packages

These are some of the NPM packages I am using at the moment. This list will probably grow over time.

- [Express](https://www.npmjs.com/package/express)
- [Nodemon](https://www.npmjs.com/package/nodemon)
- [EJS](https://www.npmjs.com/package/ejs)

## Templating engine

Some of the templating engines out there

- [EJS](https://ejs.co/)
- [Handlebars](https://pugjs.org/api/getting-started.html)
- [Pug](https://handlebarsjs.com/)

I will be using EJS as my templating engine of choice. It looks a lot like JavaScript which hopefully makes it more readable. It also seems quite powerful in its feature set.

## Sources

Keeton, B. J. (2019, 26 februari). The 11 Best Code Editors for 2019. Geraadpleegd op 21 mei 2020, van https://www.elegantthemes.com/blog/resources/best-code-editors

myThemeShop. (2020, 22 januari). 16 Best Code Editors for Windows and Mac (2019) @. Geraadpleegd op 21 mei 2020, van https://mythemeshop.com/blog/code-editors/

Smith, J. L. (2020, 15 januari). Best code editors 2020: Your guide to the top options. Geraadpleegd op 21 mei 2020, van https://www.creativebloq.com/advice/best-code-editors
