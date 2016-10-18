### Mappable Matrices
### Creating Maps
To create an image, highlight a mappable matrix, then select "Create Color Map" from the Matrix menu.
### Color Schemes
#### Divergent Schemes
Divergent color schemes are marked by the "↔" symbol. A divergent color scheme is a scheme where different colors are used to describe values at different ends of the range of values. These are especially useful for values like PCA scores, which are frequently distributed about 0.
#### Sequential Schemes
Sequential color schemes are designed for data of increasing value. These are useful for values like univariate results, which usually consist of a range of positive values.
#### Qualitative Schemes
Qualitative color schemes are used for describing qualitative data, which consist of a series of discrete values. The only qualitative scheme currently supported by Vespucci is the ColorBrewer cluster scheme. This allows for up to 9 categories. For categorical data of more than 9 classes, a spectral scheme is recommended.
#### ColorBrewer Schemes
Vespucci supports the color schemes provided by [ColorBrewer](http://colorbrewer2.org). These schemes have the following advantages:
* They scale linearly in luminosity with increased values. This means that they retain interpretability in both grayscale and color images, and that as a value increases, its brightness in the map also increases.
* They look real nice.

#### QCustomPlot Schemes
Vespucci also supports the schemes provided by the [QCustomPlot](http://www.qcustomplot.com) library, which are quite similar to the schemes provided by MATLAB and Matplotlib.
#### Vespucci Spectral Scheme
Vespucci also provides a rainbow scheme (which are [considered harmful](https://en.wikipedia.org/wiki/Considered_harmful)) that is modified to have higher values in white, rather than darker red, decreasing the possibility of very high and very low values being interpreted as similar.

### Further Reading
[Rainbow Color Map (Still) Considered Harmful](http://ieeexplore.ieee.org/document/4118486)
[ColorBrewer](http://colorbrewer2.org)
[Sequential, Diverging and Qualitative Color Schemes](http://colorbrewer2.org/learnmore/schemes_full.html)
[QCustomPlot Color Schemes](http://www.qcustomplot.com/documentation/classQCPColorGradient.html#details)