### The Normalmap will not just contain the normals, but also ambient occlusion and a heightmap

* ### Material ao:
  * ambient occlusion gets encoded into the normalmap, so that it can be decoded like this after bringing it into the range of -1 to 1
    * ``normals = normalize(normalTexture.rgb);``
    * ``ao 	= length(normalTexture.rgb);``
  * the encoding is done by multiplying the ao into the normalmap
  * ao is stored in sqrt() in a range of 17 to 255 to avoid normalmap crushing

* ### Heighmap:
  * the heightmap used for POM is stored in the alpha channel of the normalmap, a value of 0 (pure black on the heightmap) represents a depth of 25% in the block.
  * however be aware that a value of 0 on the heightmap **will** cause some issues with certain shader's POM-implementations, so a minimum of 1 is recommended instead