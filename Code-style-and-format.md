# General rules

We broadly try to follow [the Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html), but as no one is going to read the whole thing, I will pick the most important things:

## Format

### Indentation

Use 2 spaces, never tab characters.

### Column width

Try to keep lines under 80 characters long, unless it reduces readabilty.

## Naming

Give meaningful names to everything; the purpose of method/variable/etc should be clear from the name.

- File names all lowercase and `-` as the word separator if needed, for example `filename.js` and `longer-filename.js`
- Class names in `UpperCamelCase`
- Method names in `lowerCamelCase`
- Constant variable names in `CONSTANT_CASE`
- Non-constant variable names in `lowerCamelCase`

## Commenting and documentation

JSDoc is used for all classes and methods. Read the [JSDoc Getting started](https://jsdoc.app/about-getting-started.html) which contains good examples. Markdown is supported in JSDoc.

Comments inside methods are needed only if there's something magical that actually requires a comment to make it clear what's happening. In general clean code should only require JSDoc.

## Modules

Unfortunately we standardise on Node/Commonjs modules as some dependencies might not work well with ES6 modules.

## `var` vs `let`/`const`

Never declare new objects using `var`, instead use `let` and `const`.

# Prettier

[Prettier](https://prettier.io/) is used as the code formatter for JavaScript, HTML/ejs templates and CSS. The VSCode extension is recommended for new users, but the command line tool is also available (usage not covered here).

## Installing Prettier extension on Visual Studio Code

[Visual Studio Code Market Place: Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) contains the installation instructions, or you can use the VSCode builtin extension market place to find the extension (just make sure it is the same one).

## Using Prettier

[https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode#usage](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode#usage) contains verbose usage instructions. 

In general the `Ctrl-Shift-I` keyboard shortcut should command VSCode to run a code formatter, and it might ask which formatter to use (select Prettier).

Prettier might be bit silly with EJS tags, so you have to "prettify" them by hand. To avoid lot of manual labour, write the main HTML structure before EJS tags.