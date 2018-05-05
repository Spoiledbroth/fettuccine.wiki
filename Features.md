## Overview
* __Application__
    * __Inherited from Void__
        * Support for conversion of `Markdown` content to HTML5 (via erusev/Parsedown)
        * Support for serving simple static files as pages
            * easily extended to support basic weblog functionality (see `/examples/`)
    * __Extended Front-end functionality__
        * Localization using `GetText` .po files
        * HTML5 templating engine
        * Debug functionality
            * dumps all objects for inspection
        * Friendly error handling
            * off, log silently, display, log & display
    * __Extended Back-end functionality__
        * Optional configuration
        * Regex-based url routing 
            * support for lambda query variables or mod_rewrite style "pretty links" with zero configuration required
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