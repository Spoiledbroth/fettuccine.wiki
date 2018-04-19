Ideally `fettuccine` should aim to adapt the basic idea behind [Void](https://github.com/josephernest/void) in a slightly more maintainble way- namely implementing an object-oriented paradigm while adhering to [PHP-FIG](https://www.php-fig.org)'s [PSR-1](https://www.php-fig.org/psr/psr-1/), [PSR-2](https://www.php-fig.org/psr/psr-2/), and [PSR-4](https://www.php-fig.org/psr/psr-4/) specifications.

## High level feature wishlist
* Implement a simple 'hook' interface so that custom functionality can be introduced easily
* Implement a simple templating system following model-view-controller pattern
* Implement dependency injection for the post/page parsing (Parsedown), fettuccine's templating function, the url routing function (RegexRouter) etc.
* Localization support through GetText Portable Object files

## User Configuration
* Define a custom regular expression against which category names are evaluated
* Define a custom regular expression against which post/page names are evaluated
* Define whether to use "pretty urls" or query strings

## Posts
* Implement category functionality

## Pages
* Implement category functionality

## Error Handling


## Interoperability, Standards & Portability
* [PSR-1](https://www.php-fig.org/psr/psr-1/)
* [PSR-2](https://www.php-fig.org/psr/psr-2/)
* [PSR-4](https://www.php-fig.org/psr/psr-4/)
* [composer](https://www.github.com/composer/composer/) compatible 
* PHP 7.1+ support 
* basic WebAIM conformance for /examples/
* ["loose dependencies"](https://en.wikipedia.org/wiki/Dependency_injection)