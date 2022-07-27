# `QRMatrix` API

## Methods
method | return | description
------ | ------ | -----------
`__construct(Version $version, EccLevel $eccLevel, MaskPattern $maskPattern)` | - | -
`initFunctionalPatterns()` | `self` | shortcut to initialize the functional patterns
`matrix()` | array | the internal matrix representation as a 2 dimensional array
`version()` | int | the current QR Code version
`eccLevel()` | int | current ECC level
`maskPattern()` | int | the used mask pattern
`size()` | int | the absoulute size of the matrix, including quiet zone (if set). `$version * 4 + 17 + 2 * $quietzone`
`get(int $x, int $y)` | int | returns the value of the module
`set(int $x, int $y, bool $value, int $M_TYPE)` | `self` | sets the `$M_TYPE` value for the module
`flip(int $x, int $y)` | `self` | Flips the value of the module
`checkType(int $x, int $y, int $M_TYPE)` | bool | Checks whether a module is of the given $M_TYPE
`checkTypeNotIn(int $x, int $y, array $M_TYPES)` | bool | checks whether the module at ($x, $y) is not in the given array of $M_TYPES, returns true if no matches are found, otherwise false.
`check(int $x, int $y)` | bool | checks whether a module is true (dark) or false (light)
`checkNeighbours(int $x, int $y, int $M_TYPE_VALUE = null)` | int | Checks the status neighbouring modules of the given module at ($x, $y) and returns a bitmask with the results.
`setLogoSpace(int $width, int $height, int $startX = null, int $startY = null)` | `self` | Clears a space of $width * $height in order to add a logo or text.
`setQuietZone(int $quietZoneSize)` | `self` | Draws the "quiet zone" of $quietZoneSize around the matrix
`setDarkModule()` | `self` | 
`setFinderPattern()` | `self` | 
`setSeparators()` | `self` | 
`setAlignmentPattern()` | `self` | 
`setTimingPattern()` | `self` | 
`setVersionNumber()` | `self` | 
`setFormatInfo()` | `self` | 
`writeCodewords(BitBuffer $bitBuffer)` | `self` | Maps the interleaved binary data on the matrix
`mask()` | `self` | Applies/reverses the mask pattern

## Constants
name | description
---- | -----------
`M_NULL` | module not set (should never appear. if so, there's an error)
`M_DARKMODULE` | once per matrix at `$xy = [8, 4 * $version + 9]`
`M_DATA` | the actual encoded data
`M_FINDER` | the 7x7 finder patterns
`M_FINDER_DOT` | the inner 3x3 block of the finder pattern
`M_SEPARATOR` | separator lines along the finder patterns
`M_ALIGNMENT` | the 5x5 alignment patterns
`M_TIMING` | the timing pattern lines
`M_FORMAT` | format information pattern
`M_VERSION` | version information pattern
`M_QUIETZONE` | margin around the QR Code
`M_LOGO` | space for a logo image (not used yet)
`M_TEST` | test value
`IS_DARK` | sets the "dark" flag for the given value: `QRMatrix::M_DATA \| QRMatrix::IS_DARK`
