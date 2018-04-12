I would like to adapt the basic idea behind Void to be slightly more maintainble- namely implementing an object-oriented paradigm while adhering to [PHP-FIG](https://www.php-fig.org) [PSR-1](https://www.php-fig.org/psr/psr-1/), [PSR-2](https://www.php-fig.org/psr/psr-2/), and [PSR-4](https://www.php-fig.org/psr/psr-4/).

I would also like to implement a simple hook interface so that custom functionality may be introduced without needing to modify the original Fettuccine codebase. 

I would also like to implement localization functionality through GetText Portable Object files.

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
* PHP 7.1 support 
* basic WebAIM conformance for /examples/