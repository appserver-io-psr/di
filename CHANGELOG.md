# Version 4.0.0

## Bugfixes

* None

## Features

* Add missing methods stop() and postStartup() to the wrapper of the provider
* Compatibility with PHP 8 (requires at least 8.2)
* Compatibility with psr/container 1.1 and 2
* Switch unit tests to PHPUnit 10.5

# Version 3.0.0

## Bugfixes

* None

## Features

* Add @Inject annotation
* Add dependency to psr/container
* Switch to latest appserver-io/epb branch ~4.0
* Switch to latest appserver-io/lang branch ~3.0
* Remove parameters session ID and args from ProviderInterface::newInstance() method
* Remove parameter session ID from ProviderInterface::injectDependencies() method

# Version 2.0.1

## Bugfixes

* None

## Features

* Switch to latest appserver-io-psr/epb version 4.0.0

# Version 2.0.0

## Bugfixes

* None

## Features

* Add ProviderInterface::injectDependencies() method

# Version 1.0.0

## Bugfixes

* None

## Features

* Initial Release
