You can distinguish between different parts of the matrix, namely the several required patterns from the QR Code specification, and use them in different ways, i.e. to assign different colors for each part of the matrix (see the [image example](https://github.com/chillerlan/php-qrcode/blob/main/examples/image.php)).
The internal representation of the matrix stores the different values as a bit mask, where the dark value is the `$M_TYPE` value (light) with the `IS_DARK` flag turned on: `$M_TYPE | `QRMatrix::IS_DARK` where `$M_TYPE` is one of the `QRMatrix::M_*` constants.
You can manually check the value for a type like so:
```php
// for true (dark)
$value & $M_TYPE === $M_TYPE;

// for false (light)
$value  === $M_TYPE;
```
However it is way more convenient to use the `QRMatrix` methods for that:
```php
// $x: column
// $y: row

$qrMatrix->set($x, $y, true, QRMatrix::M_DATA); // sets current module as dark (true) with the M_DATA type
$qrMatrix->checkType($x, $y, QRMatrix::M_DATA); // -> true (current module is of type M_DATA)
$qrMatrix->checkType($x, $y, QRMatrix::IS_DARK); // -> true (current module is of type IS_DARK)
$qrMatrix->check($x, $y); // -> true (shortcut for checkType($x, $y, QRMatrix::IS_DARK))

```

See also [[QRMatrix#constants]].

To map the values and properly render the modules for the given `QROutputInterface`, it's necessary to overwrite the [default values](https://github.com/chillerlan/php-qrcode/blob/f15b0afe9d4128bf734c3bf1bcffae72bf7b3e53/src/Output/QROutputInterface.php#L64-L87):
```php
$options = new QROptions;

// the full module values array looks like this (with default values)
$options->moduleValues = [
	// light
	QRMatrix::M_NULL                           => false,
	QRMatrix::M_DATA                           => false,
	QRMatrix::M_FINDER                         => false,
	QRMatrix::M_SEPARATOR                      => false,
	QRMatrix::M_ALIGNMENT                      => false,
	QRMatrix::M_TIMING                         => false,
	QRMatrix::M_FORMAT                         => false,
	QRMatrix::M_VERSION                        => false,
	QRMatrix::M_QUIETZONE                      => false,
	QRMatrix::M_LOGO                           => false,
	QRMatrix::M_TEST                           => false,
	// dark
	QRMatrix::M_DARKMODULE | QRMatrix::IS_DARK => true,
	QRMatrix::M_DATA | QRMatrix::IS_DARK       => true,
	QRMatrix::M_FINDER | QRMatrix::IS_DARK     => true,
	QRMatrix::M_ALIGNMENT | QRMatrix::IS_DARK  => true,
	QRMatrix::M_TIMING | QRMatrix::IS_DARK     => true,
	QRMatrix::M_FORMAT | QRMatrix::IS_DARK     => true,
	QRMatrix::M_VERSION | QRMatrix::IS_DARK    => true,
	QRMatrix::M_FINDER_DOT | QRMatrix::IS_DARK => true,
	QRMatrix::M_TEST | QRMatrix::IS_DARK       => true,
];

// for HTML, SVG and ImageMagick
$options->moduleValues = [
	QRMatrix::M_DATA                     => '#ffffff',
	QRMatrix::M_DATA | QRMatrix::IS_DARK => '#000000',
	// ...
];

// for the GdImage output types
$options->moduleValues = [
	QRMatrix::M_DATA                     => [255, 255, 255],
	QRMatrix::M_DATA | QRMatrix::IS_DARK => [0, 0, 0],
	// ...
];

// for string/text output
$options->moduleValues = [
	QRMatrix::M_DATA                     => '0',
	QRMatrix::M_DATA | QRMatrix::IS_DARK => '1',
	// ...
];
```
