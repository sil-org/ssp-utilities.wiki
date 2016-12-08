This project includes utilities that are used by ...
* [sildisco](https://github.com/silinternational/simplesamlphp-module-sildisco) and
* [ssp-base](https://github.com/silinternational/ssp-base)

It provides business logic that determines which simplesamlphp Identity Providers can be used for authentication by a certain SP.

It also provides a utility that will gather together **remote metadata** from a folder and its sub-folders to be used by a `saml20-*-remote.php` file.

It includes **unit tests** that can be run from the `/data` folder via `$ vendor/phpunit/phpunit/phpunit tests`.  These should provide insight into what the utilities do in practice.
