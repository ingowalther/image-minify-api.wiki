# Create compressor
Create a class witch implemenets the Interface "[Compressor](https://github.com/ingowalther/image-minify-api/blob/master/src/IngoWalther/ImageMinifyApi/Compressor/Compressor.php)".

# Register the compressor
## Define Service in "config/services.yml"

Example:
```
  mozJpegCompressor:
    class: IngoWalther\ImageMinifyApi\Compressor\MozJpegCompressor
    tags:
        - { name: image.compressor, alias: jpeg}
```








