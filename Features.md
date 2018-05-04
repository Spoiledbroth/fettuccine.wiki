Ideally `fettuccine` should aim to adapt the basic idea behind [Void](https://github.com/josephernest/void) in a slightly more maintainble OOP implementation, and should be considered a "friendly fork" of that script.

## Feature overview
* __Application__
    * __Adapted from Void__
        * Support for conversion of `Markdown` content to HTML5 (via erusev/Parsedown)
        * Support for serving simple static files as pages
            * easily extended to support basic weblog functionality (see `/examples/`)
    * __Front-end__
        * Localization using `GetText` .po files
        * HTML5 templating engine
        * Debug functionality
            * dumps all objects for inspection
        * Friendly error handling
            * off, log silently, display, log & display
    * __Back-end__
        * Optional configuration
        * Regex-based url routing 
            * support for lambda query variables or mod_rewrite style "pretty links" with zero configuration required
            * support for matching and and instantiating multiple routes.
                * (ie. if you have a route defined for `/a/b` aswell as `[\/.*]/comments`, when visiting `/a/b/comments` both routes will be executed.)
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