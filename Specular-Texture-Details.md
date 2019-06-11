## What each channel represents:
* ### Red
  * Represents "perceptual" smoothness.
    * Convert perceptual smoothness to linear roughness with `roughness = pow(1 - perceptualSmoothness, 2)`
    * Convert linear roughness to perceptual smoothness with `perceptualSmoothness = 1 - sqrt(roughness)`

  For texture artists: A value of 255 (100%) results in a very smooth material (eg. polished granite). A value of 0 (0%) creates a rough material (eg. rocks).

* ### Green
  * Values from 0 to 229 represent F0, also known as reflectance.  
    This is stored non-linearly to improve the precision where it is needed.  
    Note that a value of 229 represents exactly 229 divided by 255, or approximately 90%, instead of 100%.
    * Convert this to linear F0 by squaring it.
    * Convert linear F0 to this by taking the square-root.
  * Values from 230 to 255 represent various different metals.  
    Details about this range is provided below.

  For texture artists: This can be described as the minimal reflection strength of the material. So a low f0 value results in a less intense reflection when looking directly at the material while a higher f0 value causes a stronger and more visible reflection. Unlike traditional specularity however this is not a multiplier for the reflection strength, meaning that reflections at steep angles will always be stronger (called "Fresnel", more information about that here: [Principle of the Fresnel effect](https://www.researchgate.net/figure/Principle-of-the-Fresnel-effect-the-amount-of-reflection-on-a-reflective-surface-depends_fig3_319178578) )

* ### Blue
  * #### On dielectrics:
    * Values from 0 to 64 represent porosity.
    * Values from 65 to 255 represent subsurface-scattering.
    * Both porosity and subsurface-scattering are stored linearly.
  * #### On metals:
    * Reserved for future use.

* ### Alpha
  * it can have values from 0 to 254, 0 being 0% of emissiveness and 254 being 100%.
  * This is stored linearly.

  For texture artists: the lower the value the less light it will emit, the higher the more luminescent it'll be, but never use a value of 255 since this will cause it to be ignored.

## How metals work:

In order to allow a more accurate representation of metals with the limited amount of information that can be provided, certain metals have been predefined and are selected by setting the green channel to specific values from 230 to 254.  
If you want a metal that isn't among the predefined metals, you can also set the green channel to a value of 255. In this case, the albedo will instead be used as the F0. This is less accurate, but often it still gives decent results.

Note that certain shaderpacks may not support these predefined metals, and will treat the entire range from 230 to 255 as though it had a value of 255.

** insert data sheet for predefined metals here **

## Reasoning for this specific organization:
For the red and green channels, it is fairly simple:
* Red represents smoothness in most previous formats, and there isn't a good reason to change that.
* Green represents metalness in most previous formats. Assigning values for patial metals, while not realistic, could often be used to somewhat control F0.

For the rest, we only had two channels left for emission, porosity, and subsurface-scattering, so two of them had to be stored in the same channel.
We chose to have porosity and subsurface-scattering in the same channel.

Finally, placing emission in alpha allows the texture artist to easily make the emissive map separate from the rest and then merge it with _s as the alpha channel later, exactly like we do for parallax (POM) with _n.