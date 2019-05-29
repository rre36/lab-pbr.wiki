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

## Why this this organisation for the channels ? :
 - Red is smoothness in most previous format, letting it like that simplfy the transition.
 - same goes for green

 the rest is a little more complicated.
 Note that we don't have more space in _n for more data, so SSS, Porosity and Emissiveness have to be placed in the last two channel, blue and alpha. Meanning two data will have to be placed on the same channel. We choosed Emissiveness and SSS, since SSS is used on plants, and plants don't glow in minecraft :p 
As for why it's on the alpha channel, it's because it allows for texture artist to make the emissive map separate from the rest (which is really practical) and just merge it with _s as the alpha channel later, exactly like we do for POM with _n.  

