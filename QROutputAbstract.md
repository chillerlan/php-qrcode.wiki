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
