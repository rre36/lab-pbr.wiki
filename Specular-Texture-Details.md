## Assignment of the RGBA-Channels of the Specular Texture
* ### Red
  * smoothness/inverse roughness
  * this data gets stored linearly

* ### Green
  * reflectance/f0, essential for decoding the kind of material used
  * this data gets stored in sqrt()

* ### Blue
  * porosity on dielectrics, (eventual use for anisotropy on metals in the future)
  * this data gets stored linearly

* ### Alpha
  * sss on foliage, emission on other blocks, must be between 1 and 254, otherwise the shaderpack ignores it
  * this data gets stored linearly



## Information about the creation and processing of metals:
**Materials with an f0>0.9 will be processed as metallic**

Metallic elements no longer use the f0 data for calculating the f0, but the albedo texture instead, allowing for more accurate results and more control over the resulting colored fresnel effect.