Ideally `fettuccine` should aim to adapt the basic idea behind [Void](https://github.com/josephernest/void) in a slightly more maintainble way- namely implementing an object-oriented paradigm while adhering to [PHP-FIG](https://www.php-fig.org)'s [PSR-1](https://www.php-fig.org/psr/psr-1/), [PSR-2](https://www.php-fig.org/psr/psr-2/), and [PSR-4](https://www.php-fig.org/psr/psr-4/) specifications.

## High level feature wishlist
* Lightweight 'hook' interface so that custom functionality can be introduced easily
* Simple templating system following model-view-controller pattern
* Implement dependency injection for the post/page parsing (`Parsedown`), fettuccine's templating function, the url routing function (`RegexRouter`) etc.
* Localization support through GetText Portable Object files
* Small get/modify/set API for posts/pages... otp support?
* Lightweight error handling functionality

## Available configuration options
* _`site_name`_ Site name
* _`hostname`_ URL
* _`api`_ boolean, enable or disable remote API
* _`locale`_ en_us or custom translation
* _`gmt_offset`_ define custom gmt offset, else server time is used
* _`date_format`_ custom php date format, else default is ISO 8601 eg. `date('c')`
* _`category`_ RegExp against which category names are evaluated
* _`permalink`_ RegExp against which post/page names are evaluated
* _`mod_rewrite`_ Support for "pretty urls" as well as query strings
* _`extensions`_ Extensions to include at runtime
* _`debug`_ 0: do not display errors, 1: log errors silently, 2: log & display errors, 3: display errors
* _`debug_log`_ full path to error logfile

## Posts
* Implement category functionality

## Pages
* Implement category functionality

## Interoperability, Standards & Portability
* [PSR-1](https://www.php-fig.org/psr/psr-1/)
* [PSR-2](https://www.php-fig.org/psr/psr-2/)
* [PSR-4](https://www.php-fig.org/psr/psr-4/)
* [composer](https://www.github.com/composer/composer/) compatible 
* PHP 7.1+ support 
* basic WebAIM conformance for provided example code
* ["loose dependencies"](https://en.wikipedia.org/wiki/Dependency_injection)