## Assignment of the RGBA-Channels of the Specular Texture
* ### Red
  * smoothness/inverse roughness
  * encoding math: ``smoothnessData = 1-sqrt(roughness)`` with roughness being ``1.0-smoothness``
  * decoding math: ``roughness = pow2(1-smoothnessData)``

* ### Green
  * reflectance/f0, essential for decoding the kind of material used
  * this data gets stored in sqrt()

* ### Blue
  * porosity on dielectrics, (eventual use for anisotropy on metals in the future)
  * this data gets stored linearly

* ### Alpha
  * sss/emission, must be between 1 and 254, otherwise the shaderpack ignores it
  * 1-127 are used for subsurface scattering, 128-254 are used for emission
  * this data gets stored linearly

**As of now the blue channel and 1-127 of the alpha channel are reserved for future use on metals**.

## Information about the creation and processing of metals:
**Materials with an f0>0.9 will be processed as metallic**

Metallic elements no longer use the f0 data for calculating the f0, but the albedo texture instead, allowing for more accurate results and more control over the resulting colored fresnel effect.