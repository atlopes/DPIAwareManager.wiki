## Optimize graphics for higher DPI monitors

Bitmap images do not scale up smoothly. As the size of the image grows, the quality will degrade.

Following the Microsoft guidelines, DPIAwareManager supports different versions of an image according to the scale of the monitor on which it will be displayed.

The value of the properties `Picture`, `PictureVal`, and `Icon`, can have counterparts for other scale percentages that may be used. The target percentage is indicated as a suffix in the name of the alternative property.

For instance, if there is an image targeted at the regular 96 DPI, 100% scale, and a higher-definition version targeted at 144 DPI, 150% scale, a control may hold the following properties

```foxpro
Picture = "regular.png"
Picture100 = "regular.png"
Picture150 = "high-quality.png"
```

When moving a form from a scale to another, the DPI manager chooses the best alternative available. Using the example, in monitors scaled at 100% or 125%, `Picture100` will be used (meaning that its value will be copied to the `Picture` property). In monitors scaled at 150% or 200%, `Picture150` will be used instead.

If an alternative exists for a given property, and there is no alternative property for the standard scale of 100%, the manager automatically creates one based on the original property. That is, the above list of properties is equivalent to

```foxpro
Picture = "regular.png"
Picture150 = "high-quality.png"
```

For `_Screen` and top-level forms, use icons with greater sizes: not only the 16 and 32 pixels that regular VFP applications expect but also 48 and 64 pixels sizes for displaying in High-DPI monitors and scales.
