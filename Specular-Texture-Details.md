## Assignment of the RGBA-Channels of the Specular Texture
* ### Red
  * smoothness/inverse roughness
  * encoding math: ``smoothnessData = 1-sqrt(roughness)`` with roughness being ``1.0-smoothness``
  * decoding math: ``roughness = pow2(1-smoothnessData)``

* ### Green
  * reflectance/f0, essential for decoding the kind of material used
  * this data gets stored in sqrt()

* ### Blue
  * #### on dielectrics:
    * porosity in 0-64, sss in 65-255
    * this data gets stored linearly
  * #### on metals:
    * reserved for future use

* ### Alpha
  * emission, must be between 1 and 254, otherwise the shaderpack ignores it
  * this data gets stored linearly

## Information about the creation and processing of metals:
**Materials with an f0>230 will be processed as metallic**

Certain metal types will be hardcoded into the shaderpack and applied based on the f0 value. These hardcoded metals are assigned to certain values between 230 and 254, so that they can be properly decoded by the shaderpack. However certain shaderpacks may not make use of the hardcoded metals and use the regular albedo based metallic fresnel instead.

A f0 value of 255 will tell the shaderpack to use the old albedo based method instead of hardcoded values.

* insert data sheet for hardcoded metal values *

## Why this organisation for the channels ? :
 - red is smoothness in most previous formats, letting it like that simplifies the transition.
 - same goes for green

The rest is a little more complicated.
Note that we don't have space in _n for more data, so SSS, Porosity and Emission have to be placed in the last two channels, blue and alpha. Meaning the two attributes will have to be stored in the same channel. We choose Emission and SSS, since SSS is used on plants, and plants don't glow in Minecraft :p 

As for why it's on the alpha channel, it is because it allows the texture artist to make the emissive map separate from the rest (which is really practical) and just merge it with _s as the alpha channel later, exactly like we do for POM with _n.  

