Ideally `fettuccine` should aim to adapt the basic idea behind [Void](https://github.com/josephernest/void) in a slightly more maintainble way- namely implementing an object-oriented paradigm while attempting to remain as unopinionated and open-ended in design as possible.

`fettuccine` is a lightweight webpage creation platform. It is designed to be as unobtrusive and extensible as possible, and ships with a single model implementation: `Model\File`. Accordingly, `fettuccine` is able to display directories of files and individual files themselves with little to no configuration necessary on your part.

`fettuccine` implements a few additional features to ease the life of the webmaster, namely:
* a simple templating engine
* a debug function
* error handling
    * off, display, log silently, log & display

## Feature overview
* __Application__
    * Implements a lightweight "plugin" layer for custom functionality
    * Localization using `GetText` .po files
    * Configuration options
* __Codebase__
    * Composer-compatible
    * Reorganized source following model-view-controller (MVC) pattern
    * Portable codebase
    * Loose coupling
    * Codebase adheres to:
        * [PSR-1](https://www.php-fig.org/psr/psr-1/)
        * [PSR-2](https://www.php-fig.org/psr/psr-2/)
        * [PSR-4](https://www.php-fig.org/psr/psr-4/)
        * Law of Demeter (AKA. principle of least-knowledge)