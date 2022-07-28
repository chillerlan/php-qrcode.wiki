The `QROutputAbstract` class is the foundation of all output modules - it implements the `QROutputInterface` and provides some basic functionality.

##  Protected methods
method | return | description
------ | ------ | -----------
`__construct(SettingsContainerInterface $options, QRMatrix $matrix)` | - | 
`setMatrixDimensions()` | void | Sets/updates the matrix dimensions. Call this method if you modify the matrix from within your custom module in case the dimensions have been changed
`setModuleValues()` | void | Sets the initial module values
`moduleValueIsValid($value)` | bool | (abstract) Determines whether the given value is valid
`getModuleValue($value)` | mixed | (abstract) Returns the final value for the given input (return value depends on the output module)
`getDefaultModuleValue(bool $isDark)` | mixed | (abstract) Returns a default value for either dark or light modules (return value depends on the output module)
`toBase64DataURI(string $data, string $mime)` | string | Returns a base64 data URI for the given string and mime type
`saveToFile(string $data, string $file)` | void | saves the qr data to a file
`collectModules(Closure $transform)` | array | collects the modules per `QRMatrix::M_*` type and runs a transform function on each module and returns an array with the transformed modules. The transform callback is called with the following parameters: `$x` - current column, `$y` - current row, `$M_TYPE` - field value, `$M_TYPE_LAYER` - (possibly modified) field value that acts as layer id

### Setting module values
[`QROutputAbstract::setModuleValues()`](https://github.com/chillerlan/php-qrcode/blob/f15b0afe9d4128bf734c3bf1bcffae72bf7b3e53/src/Output/QROutputAbstract.php#L82-L92) calls the 3 abstract methods `moduleValueIsValid()`, `getModuleValue()` and `getDefaultModuleValue()` to fill [[the module value map|Custom module values]] with the values given via `QROptions::$moduleValues`:
```php
		foreach($this::DEFAULT_MODULE_VALUES as $M_TYPE => $defaultValue){
			$value = $this->options->moduleValues[$M_TYPE] ?? null;

			$this->moduleValues[$M_TYPE] = $this->moduleValueIsValid($value)
				? $this->getModuleValue($value)
				: $this->getDefaultModuleValue($defaultValue);
		}
```

In the following example we'll create these methods for the `GdImage` output, as [`imagecolorallocate()`](https://www.php.net/manual/function.imagecolorallocate) etc. accepts 3 values for RGB color - we'll supply these as a 3 element array, where each value is an integer between 0 and 255 (`[rrr, ggg, bbb]`).

First we need to validate the input:
```php
	protected function moduleValueIsValid($value):bool{

		// nowhere near valid
		if(!is_array($value) || count($value) !== 3){
			return false;
		}

		// now iterate over the values
		foreach($value as $color){
			if(!is_int($color) || $color < 0 || $color > 255){
				return false;
			}
		}

		return true; // yay!
	}
```
Now we can fetch the value:
```php
	protected function getModuleValue($value):array{
		// we call array_values() to not run into string-key related issues
		return array_values($value);
	}
```
And finally we need to provide default values:
```php
	protected function getDefaultModuleValue(bool $isDark):array{
		return $isDark ? [0, 0, 0] : [255, 255, 255];
	}
```
Now that everything is ready and set, we can call `imagecolorallocate()` like so:
```php
		$color = imagecolorallocate($this->image, ...$this->moduleValues[$M_TYPE]);
```

### Collecting modules
One of the last steps before output is iterating over the whole matrix and assign the values to the modules. This process varies between the various output types, however it turns out that string based formats, such as [SVG](https://github.com/chillerlan/php-qrcode/blob/f15b0afe9d4128bf734c3bf1bcffae72bf7b3e53/src/Output/QRMarkupSVG.php#L75), HTML or XML based markup or even [Postscript](https://github.com/chillerlan/php-qrcode/blob/f15b0afe9d4128bf734c3bf1bcffae72bf7b3e53/src/Output/QREps.php#L76) can be handled in a similar way and that's where [`QROutputAbstract::collectModules()`](https://github.com/chillerlan/php-qrcode/blob/f15b0afe9d4128bf734c3bf1bcffae72bf7b3e53/src/Output/QROutputAbstract.php#L143-L184) comes in handy.

In the most basic example we'll just call it with a very simple callback:
```php
		$paths = $this->collectModules(fn(int $x, int $y):string => sprintf('M%1$s %2$s h1 v1 h-1Z', $x, $y));
```
That's it! You now have a handy array with the modules sorted by `$M_TYPE` (`array_keys($this->moduleValues)`), which you can iterate over and `implode()` as you prefer:
```php
		$svgPaths = [];

		foreach($paths as $M_TYPE => $modules){
			// do stuff
			$svgPaths [] = sprintf('<path class="path-%s" d="%s"/>', $M_TYPE, implode(' ', $modules));
		}

		return implode($this->options->eol, $svgPaths);
```
