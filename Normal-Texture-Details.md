### The Normalmap will not just contain the normals, but also ambient occlusion and a heightmap

* ### Material ao:
  * ambient occlusion gets encoded into the normalmap, so that it can be decoded like this
    * ``normals = normalize(normalTexture.rgb);``
    * ``ao 	= length(normalTexture.rgb);``
  * the encoding is done by multiplying the ao into the normalmap

* ### Heighmap:
  * the heightmap used for POM or possibly displacement in the future will be stored in the alpha channel of the normalmap