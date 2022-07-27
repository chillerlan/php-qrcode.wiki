# `QRCode` API
Deprecated methods and constants are ~~striked out~~.

##  Methods
method | return | description
------ | ------ | -----------
`__construct(QROptions $options = null)` | - | see [`SettingsContainerInterface`](https://github.com/chillerlan/php-settings-container/blob/main/src/SettingsContainerInterface.php)
`render(string $data, string $file = null)` | mixed, `QROutputInterface::dump()` | renders a QR Code for the given `$data` and `QROptions`, saves `$file` optionally
`getMatrix(string $data)` | `QRMatrix` | returns a `QRMatrix` object for the given `$data` and current `QROptions`
`clearSegments()` | `self` | Clears the data segments array
`addNumericSegment(string $data)` | `self` | Adds a numeric data segment
`addAlphaNumSegment(string $data)` | `self` | Adds an alphanumeric data segment
`addKanjiSegment(string $data)` | `self` | Adds a Kanji data segment
`addByteSegment(string $data)` | `self` | Adds an 8-bit byte data segment
`addEciDesignator(int $encoding)` | `self` | Adds a standalone ECI designator
`addEciSegment(int $encoding, string $data)` | `self` | Adds an ECI data segment (including designator)
`readFromFile(string $path)` | `DecoderResult` | Reads a QR Code from a given file
`readFromBlob(string $blob)` | `DecoderResult` | Reads a QR Code from the given data blob
`readFromSource(LuminanceSourceInterface $source)` | `DecoderResult` | Reads a QR Code from the given luminance source
~~`isNumber(string $string)`~~ | bool | checks if a string qualifies for `Number` -> `Number::validateString()`
~~`isAlphaNum(string $string)`~~ | bool | checks if a string qualifies for `AlphaNum` -> `AlphaNum::validateString()`
~~`isKanji(string $string)`~~ | bool | checks if a string qualifies for `Kanji` -> `Kanji::validateString()`
~~`isByte(string $string)`~~ | bool | checks if a string is non-empty -> `Byte::validateString()`

##  Constants
name | description
---- | -----------
~~`VERSION_AUTO`~~ | `QROptions::$version` -> `Version::AUTO`
~~`MASK_PATTERN_AUTO`~~ | `QROptions::$maskPattern` -> `MaskPattern::AUTO`
~~`OUTPUT_MARKUP_SVG`~~ | `QROptions::$outputType` markup -> `QROutputInterface::MARKUP_SVG`
~~`OUTPUT_MARKUP_HTML`~~ | `QROptions::$outputType` markup -> `QROutputInterface::MARKUP_HTML`
~~`OUTPUT_IMAGE_PNG`~~ | `QROptions::$outputType` image -> `QROutputInterface::GDIMAGE_PNG`
~~`OUTPUT_IMAGE_JPG`~~ | `QROptions::$outputType` image -> `QROutputInterface::GDIMAGE_JPG`
~~`OUTPUT_IMAGE_GIF`~~ | `QROptions::$outputType` image -> `QROutputInterface::GDIMAGE_GIF`
~~`OUTPUT_STRING_JSON`~~ | `QROptions::$outputType` string -> `QROutputInterface::STRING_JSON`
~~`OUTPUT_STRING_TEXT`~~ | `QROptions::$outputType` string -> `QROutputInterface::STRING_TEXT`
~~`OUTPUT_IMAGICK`~~ | `QROptions::$outputType` ImageMagick -> `QROutputInterface::IMAGICK`
~~`OUTPUT_FPDF`~~ | `QROptions::$outputType` PDF, using [FPDF](https://github.com/setasign/fpdf) -> `QROutputInterface::FPDF`
~~`OUTPUT_CUSTOM`~~ | `QROptions::$outputType`, requires `QROptions::$outputInterface` -> `QROutputInterface::CUSTOM`
~~`ECC_L`~~ | ECC-Level: 7% in `QROptions::$eccLevel` -> `EccLevel::L`
~~`ECC_M`~~ | ECC-Level: 15% in `QROptions::$eccLevel` -> `EccLevel::M`
~~`ECC_Q`~~ | ECC-Level: 25% in `QROptions::$eccLevel` -> `EccLevel::Q`
~~`ECC_H`~~ | ECC-Level: 30% in `QROptions::$eccLevel` -> `EccLevel::H`
~~`DATA_NUMBER`~~ | `QRDataModeInterface::$datamode` -> `Mode::NUMBER`
~~`DATA_ALPHANUM`~~ | `QRDataModeInterface::$datamode` -> `Mode::ALPHANUM`
~~`DATA_BYTE`~~ | `QRDataModeInterface::$datamode` -> `Mode::BYTE`
~~`DATA_KANJI`~~ | `QRDataModeInterface::$datamode` -> `Mode::KANJI`

