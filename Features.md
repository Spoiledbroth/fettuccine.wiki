Ideally `fettuccine` should aim to adapt the basic idea behind [Void](https://github.com/josephernest/void) in a slightly more maintainble way- namely implementing an object-oriented paradigm while adhering to [PHP-FIG](https://www.php-fig.org)'s [PSR-1](https://www.php-fig.org/psr/psr-1/), [PSR-2](https://www.php-fig.org/psr/psr-2/), and [PSR-4](https://www.php-fig.org/psr/psr-4/) specifications.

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