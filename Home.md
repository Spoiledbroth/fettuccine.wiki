The aim of this project is to follow as closely as possible the philosophy behind [josephernest/void](https://github.com/josephernest/void), which is a very small website creation tool using [erusev/Parsedown](https://github.com/erusev/parsedown/) as the page content parser. 

## Introduction
`fettuccine` is a lightweight webpage creation platform. It is designed to be as unobtrusive and extensible as possible, and ships with a single model implementation: `Model\File`. Accordingly, `fettuccine` is able to display directories of files and individual files themselves with little to no configuration necessary on your part.

`fettuccine` implements a few additional features to ease the life of the webmaster, namely:
* a simple HTML5 templating engine
* a simple Markdown parser (erusev/Parsedown)
* a debug function
* error handling
    * off, display, log silently, log & display
