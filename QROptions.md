# `QROptions` API
(via `QROptionsTrait`)

## Properties
property | type | default | allowed | description
-------- | ---- | ------- | ------- | -----------
`$version` | int | `Version::AUTO` | 1...40, `Version::AUTO` | the [QR Code version number](http://www.qrcode.com/en/about/version.html)
`$versionMin` | int | 1 | 1...40 | Minimum QR version (if `$version = QRCode::VERSION_AUTO`)
`$versionMax` | int | 40 | 1...40 | Maximum QR version (if `$version = QRCode::VERSION_AUTO`)
`$eccLevel` | int | `EccLevel::L` | `EccLevel::X` | Error correct level, where X = L (7%), M (15%), Q (25%), H (30%)
`$maskPattern` | int | `MaskPattern::AUTO` | 0...7, `MaskPattern::AUTO` | Mask Pattern to use
`$addQuietzone` | bool | `true` | - | Add a "quiet zone" (margin) according to the QR code spec
`$quietzoneSize` | int | 4 | clamped to 0 ... `$matrixSize / 2` | Size of the quiet zone
`$outputType` | string | `QROutputInterface::MARKUP_SVG` | `QROutputInterface::XXX` | built-in output type, XXX can be one of: `MARKUP_HTML`, `MARKUP_SVG`, `GDIMAGE_PNG`, `GDIMAGE_JPG`, `GDIMAGE_GIF`, `STRING_TEXT`, `STRING_JSON`, `IMAGICK`, `EPS`, `FPDF`, `CUSTOM`
`$outputInterface` | string | `null` | * | FQCN of the custom `QROutputInterface` if `QROptions::$outputType` is set to `QROutputInterface::CUSTOM`
`$cachefile` | string | `null` | * | optional cache file path
`$eol` | string | `PHP_EOL` | * | newline string (HTML, SVG, TEXT)
`$scale` | int | 5 | * | size of a QR code pixel (SVG, IMAGE_*), HTML -> via CSS
`$cssClass` | string | `null` | * | a common css class
`$svgOpacity` | float | 1.0 | 0...1 | 
`$svgDefs` | string | * | * | anything between [`<defs>`](https://developer.mozilla.org/docs/Web/SVG/Element/defs)
`$svgViewBoxSize` | int | `null` | * | a positive integer which defines width/height of the [viewBox attribute](https://css-tricks.com/scale-svg/#article-header-id-3)
`$svgPreserveAspectRatio` | string | 'xMidYMid' | * | see https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/preserveAspectRatio
`$svgWidth` | string| null | * | optional "width" attribute with the specified value (note that the value is not checked!)
`$svgHeight` | string | null | * | optional "height" attribute with the specified value (note that the value is not checked!)
`$connectPaths` | bool | `false` | - | whether to connect the paths for the several module types to avoid weird glitches when using gradients etc.
`$excludeFromConnect` | array | `[]` | `int[]` | specify which paths/patterns to exclude from connecting if $svgConnectPaths is set to true
`$drawCircularModules` | bool  | `false` | - | specify whether to draw the modules as filled circles
`$circleRadius` | float | 0.45 | 0.1...0.75 | specifies the radius of the modules when $svgDrawCircularModules is set to true
`$keepAsSquare` | array | `[]` | `int[]` | specifies which module types to exclude when $svgDrawCircularModules is set to true
`$textDark` | string | '🔴' | * | string substitute for dark
`$textLight` | string | '⭕' | * | string substitute for light
`$markupDark` | string | '#000' | * | markup substitute for dark (CSS value)
`$markupLight` | string | '#fff' | * | markup substitute for light (CSS value)
`$returnResource` | bool | `false` | - | Return the image resource instead of a render if applicable.
`$imageBase64` | bool | `true` | - | whether to return the image data as base64 or raw like from `file_get_contents()`
`$imageTransparent` | bool | `true` | - | toggle transparency (no jpeg support)
`$imageTransparencyBG` | array | `[255, 255, 255]` | `[R, G, B]` | the RGB values for the transparent color, see [`imagecolortransparent()`](http://php.net/manual/function.imagecolortransparent.php)
`$pngCompression` | int | -1 | -1 ... 9 | `imagepng()` compression level, -1 = auto
`$jpegQuality` | int | 85 | 0 - 100 | `imagejpeg()` quality
`$imagickFormat` | string | 'png' | * | ImageMagick output type, see `Imagick::setType()`
`$imagickBG` | string | `null` | * | ImageMagick background color, see `ImagickPixel::__construct()`
`$fpdfMeasureUnit` | string | 'pt' | * | Measurement unit for FPDF output: pt, mm, cm, in
`$moduleValues` | array | `null` | * | Module values map, see [[Custom module values]]
`$readerUseImagickIfAvailable` | bool | `false` | - | use Imagick (if available) when reading QR Codes
`$readerGrayscale` | bool | `false` | - | grayscale the image before reading
`$readerIncreaseContrast` | bool | `false` | - | increase the contrast before reading
`$addLogoSpace` | bool | `false` | - | Toggles logo space creation
`$logoSpaceWidth` | int | 0 | * | width of the logo space
`$logoSpaceHeight` | int | 0 | * | height of the logo space
`$logoSpaceStartX` | int  | `null` | * | optional horizontal start position of the logo space (top left corner)
`$logoSpaceStartY` | int  | `null` | * | optional vertical start position of the logo space (top left corner)
