# ConvertCubeMap

* Converts a horizontal cube cross to individual cube layers (faces), or...
* Converts 6 individual cube layers to horizontal cubeCross

1. Select: File > Scripts > IntelTextureWorks-ConvertCubeMap

# CubeMapGaussianBlur

* Blurs individual cube layers (faces) by radius value

1. Start Options
    * Horizontal cube cross and convert it to individual layers (faces), or...
    * Individual cube layers
2. Select: File > Scripts > IntelTextureWorks-CubeMapGaussianBlur
3. Enter radius value of 1-200 > Ok
4. Script will begin processing faces 1-6 of 6 (this can take a while depending on resolution)
5. FinalTouchUp means it's almost done.
6. Saving Options:
  * Save as Intel Texture Works Type: "Cube Map from Layers", or...
  * Convert layers to cross w/ConvertCubeMap script, then save as Type: "Cube Map from crossed image"