# structure
**This is still a development build**

## What is structure?
`structure` is a stylesheet for adding the initial layout and structure to a website or web application. Contains the `CSS` for a responsive `section` and `container` to manage layouts across pages. Open-source and released under the [MIT licence](https://github.com/hackdanismo/structure/blob/main/LICENSE).

Can be used alongside the `reset` and `grid` projects:

- [reset](https://github.com/hackdanismo/reset)
- [grid](https://github.com/hackdanismo/grid)

## How to use
Download the `structure.css` or `structure.min.css` stylesheets and add to your web project in the same location as all other CSS stylesheets. It is recommended to use the `structure.min.css` stylesheet for production as this has a reduced file size and has been optimised for production websites.

+ [structure.css](https://github.com/hackdanismo/structure/blob/main/structure.css)
+ [structure.min.css](https://github.com/hackdanismo/structure/blob/main/structure.min.css)

Once downloaded, add the structure stylesheet to the `<head>` section of your `HTML`.

```html
<!DOCTYPE html>
<html lang="en">
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="This is where the description for the webpage is placed.">

    <title>Webpage Title</title>

    <!-- Include the structure CSS stylesheet -->
    <link rel="stylesheet" href="structure.min.css">
</html>
```

The `structure` will now be added to your webpage.

## Development

### Clone the repository
To clone the repository locally, use the following terminal commands:

```shell
# SSH
$ git clone git@github.com:hackdanismo/structure.git
# HTTPS
$ git clone https://github.com/hackdanismo/structure.git

# Change directory once the repo is cloned
$ cd structure
```

### Set the Node version
It is recommended to set `Node` to the recommended version. For this [nvm](https://github.com/nvm-sh/nvm) `(Node Version Manager)` is used.

```shell
# Install the Node version specified, if not already installed
$ nvm install
# This will set the recommended Node version, if installed, using nvm
$ nvm use
```

### Minify the stylesheet
CSS changes should be made inside of the `structure.css` stylesheet file. Once changes are made, the minified file, `structure.min.css` should be updated. The `clean-css-cli` npm package is used to minify the CSS code.

```shell
$ npm run minify:css
```

### Bundle Stylesheets
For projects that use multiple stylesheets, there maybe a need to bundle multiple CSS files into a single stylesheet for use is a project. 

Begin by installing `Bun`:

```bash
# Install globally using npm if Node is installed
$ npm install -g bun
# Install using Homebrew on macOS
$ brew install oven-sh/bun/bun

# macOS or Linux (Terminal)
$ curl -fsSL https://bun.sh/install | bash
# Windows (Powershell)
$ powershell -c "irm bun.sh/install.ps1 | iex"
```

Within the project, create a `main.css` stylesheet and use the `@import` directive to import all CSS stylesheets into a single file during the build process.

```css
/* main.css */

@import "./reset.css";
@import "./grid.css";
@import "./structure.css";
```

The file structure example:

```
my-project/
├── src/
│   └── styles/
│       ├── main.css
│       ├── reset.css
│       ├── grid.css
│       ├── structure.css
├── dist/
│   ├── main.css
├── index.html
└── package.json
```

Run the following command from the project root:

```bash
# Generate the bundled stylesheet and retain the name of main.css in the dist/ directory
$ bun build ./src/styles/main.css --outdir ./dist
# Minified stylesheet that is output as main.css
$ bun build ./src/styles/main.css --outdoor ./dist --minify
# To set the name of the output file and location of the bundled stylesheet
$ bun build ./src/styles/main.css --outfile ./dist/styles.css
# Minified version with a custom filename
$ bun build ./src/styles/main.css --outfile ./dist/styles.min.css --minify
# Combined
$ bun build ./src/styles/main.css --outdir ./dist --entry-naming "styles.min.css" --minify

# Generate a cache busting name:
$ bun build ./src/styles/main.css --outdir ./dist --entry-naming "styles.[hash].css" --minify
```

Alternatively, add build scripts to the `package.json` file:

```json
{
  "scripts": {
    "build:css": "bun build ./src/styles/main.css --outdir ./dist --minify",
    "watch:css": "bun build ./src/styles/main.css --outdir ./dist --watch"
  }
}
```

For production:

```bash
$ bun run build:css
```

For development, automatically rebuilding whenever a stylesheet changes:

```bash
$ bun run watch:css
```

This will generate a `dist/` directory inside of the project folder containing the `main.css` stylesheet for use in the project. Update the `HTML` to point to this stylesheet:

```html
<link rel="stylesheet" href="./dist/main.css">
```

## Licence
The project is created by `Dan Jackson` and released under the [MIT licence](https://github.com/hackdanismo/structure/blob/main/LICENSE).
