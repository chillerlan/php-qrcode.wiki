**Installing this package requires [composer](https://getcomposer.org). Please do not open an issue to complain about "monopolizing the implementation" or similar. We had that before and really don't care.**

## Terminal
`composer require chillerlan/php-qrcode`

If you want to install the package from a specific tag or commit, do as follows:

- `composer require chillerlan/php-qrcode:4.3.4`
- `composer require chillerlan/php-qrcode:dev-main#f15b0afe9d4128bf734c3bf1bcffae72bf7b3e53`


## composer.json
```json
{
	"require": {
		"php": "^7.4",
		"chillerlan/php-qrcode": "dev-main"
	}
}
```

Note: replace `dev-main` with a [version constraint](https://getcomposer.org/doc/articles/versions.md#writing-version-constraints), e.g. `^4.3` - see [releases](https://github.com/chillerlan/php-qrcode/releases) for valid versions.
For PHP version ...
  - [7.4+ use `^4.3`](https://github.com/chillerlan/php-qrcode/tree/v4.3.x)
  - [7.2+ use `^3.4.1`](https://github.com/chillerlan/php-qrcode/tree/v3.2.x) (v3.4.1 also supports PHP8)
  - [7.0+ use `^2.0`](https://github.com/chillerlan/php-qrcode/tree/v2.0.x)
  - [5.6+ use `^1.0`](https://github.com/chillerlan/php-qrcode/tree/v2.0.x-php5) (please let PHP 5 die!)

In case you want to keep using `dev-main`, specify the hash of a commit to avoid running into unforseen issues like so: `dev-main#cb69751c3bc090a7fdd2f2601bbe10f28d225f10`

### Version switch
If your application supports older PHP versions *and* only uses the most basic `QRCode` syntax `(new QRCode)->render($data)`, then you can add a version switch to your `composer.json` to allow installing a `php-qrcode` version that suits the platform it runs on:

```json
{
	"require": {
		"php": "^5.6 || ^7.0 || ^8.0",
		"chillerlan/php-qrcode": "^1.0 || ^2.0 || ^3.4 || ^4.3"
	}
}
```

## Manual installation
Download the desired version of the package from [master](https://github.com/chillerlan/php-qrcode/archive/master.zip) or
[release](https://github.com/chillerlan/php-qrcode/releases) and extract the contents to your project folder. After that:
- run `composer install` (or `update`) in the package root directory to install the required dependencies and generate `./vendor/autoload.php`.

Profit!

### Can i use this library without using composer?

You can, but it's absolutely not recommended, nor supported. 

With that said, I'll leave you with this info:

- [download the .zip](https://github.com/chillerlan/php-qrcode/releases) for a version of your choice and also of any required (not dev) dependency listed in the `composer.json` for that version (you can find links to the respective repos [on packagist](https://packagist.org/packages/chillerlan/php-qrcode))
- extract the files into your library folder
- include the files manually or with whatever autoloader you are using
- good luck!

## Version & extension requirements
PSA: [PHP versions <= 7.3 are EOL](https://www.php.net/supported-versions.php) and therefore the respective `QRCode` versions are also no longer supported!

- **v5**: PHP `^7.4 || ^8.0`, `ext-mbstring` (`ext-gd` or `ext-imagick` required for reading QR Codes)
- **v4**: PHP `^7.4 || ^8.0`, `ext-gd`, `ext-mbstring`
- **v3**: PHP `^7.2`, `ext-gd`, `ext-mbstring`
- **v2**: PHP `>=7.0.3`, `ext-gd`, `ext-mbstring`
- **v1**: PHP `>=5.6`, `ext-gd`, `ext-mbstring`