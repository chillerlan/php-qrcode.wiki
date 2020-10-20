**Installing this package requires [composer](https://getcomposer.org). Please do not open an issue to complain about "monopolizing the implementation" or similar. We had that before and really don't care.**

## Terminal
`composer require chillerlan/php-qrcode`

## composer.json
```json
{
	"require": {
		"php": "^7.4",
		"chillerlan/php-qrcode": "dev-main"
	}
}
```

Note: replace `dev-main` with a [version constraint](https://getcomposer.org/doc/articles/versions.md#writing-version-constraints), e.g. `^3.2` - see [releases](https://github.com/chillerlan/php-qrcode/releases) for valid versions.
For PHP version ... 
  - 7.4+ use `^4.2`
  - 7.2+ use `^3.3`
  - 7.0+ use `^2.0`
  - 5.6+ use `1.0.9` (please let PHP 5 die!)

## Manual installation
Download the desired version of the package from [master](https://github.com/chillerlan/php-qrcode/archive/master.zip) or
[release](https://github.com/chillerlan/php-qrcode/releases) and extract the contents to your project folder. After that:
- run `composer install` (or `update`) in the package root directory to install the required dependencies and generate `./vendor/autoload.php`.

Profit!