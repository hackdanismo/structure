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
# This will set the recommended Node version, if installed, using nvm
$ nvm use
```

### Minify the stylesheet
CSS changes should be made inside of the `structure.css` stylesheet file. Once changes are made, the minified file, `structure.min.css` should be updated. The `clean-css-cli` npm package is used to minify the CSS code.

```shell
$ npm run minify:css
```

## Licence
The project is created by `Dan Jackson` and released under the [MIT licence](https://github.com/hackdanismo/structure/blob/main/LICENSE).
