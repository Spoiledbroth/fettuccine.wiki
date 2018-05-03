Ideally `fettuccine` should aim to adapt the basic idea behind [Void](https://github.com/josephernest/void) in a slightly more maintainble OOP implementation, and should be considered a "friendly fork" of that script.

## Introduction
`fettuccine` is a lightweight webpage creation platform. It is designed to be as unobtrusive and extensible as possible, and ships with a single model implementation: `Model\File`. Accordingly, `fettuccine` is able to display directories of files and individual files themselves with little to no configuration necessary on your part.

`fettuccine` implements a few additional features to ease the life of the webmaster, namely:
* a simple templating engine
* a debug function
* error handling
    * off, display, log silently, log & display

## Feature overview
* __Application__
    * Lightweight "plugin" functionality (ie. develop additional functionality without modifying existing codebase)
    * Localization using `GetText` .po files
    * Optional configuration options
* __Codebase__
    * Composer-compatible
    * Portable codebase
    * Loose coupling
    * Codebase adheres to:
        * Model-View-Controller (MVC) pattern
            * Law of Demeter (AKA. principle of least-knowledge)
        * [PSR-1](https://www.php-fig.org/psr/psr-1/)
        * [PSR-2](https://www.php-fig.org/psr/psr-2/)
        * [PSR-4](https://www.php-fig.org/psr/psr-4/)