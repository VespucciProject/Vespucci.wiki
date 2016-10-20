## Single Band
## Band Ratio
## Concatenating Univariate Results
You may want to [[perform multivariate analysis|Analyzing-Matrices]] on univariate results for multiple peak regions. You can do this by concatenating multiple univariate analysis results together. For each metric, the columns will be in alphabetical order of the selected univariate results names.
## Calculated Metrics
| Metric                                    | Description                                                                                                                                        |
|-------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
|Adjusted Area                              |The trapezoidal sums of the specified region between the inflection points (minima of the first derivative) after substraction of the local baseline|
|Adjusted Area Between Inflection Points    |The trapezoidal sums of the specified region after subtraction of the local baseline                                                                |
|Adjusted Peak Intensities                  |The local maxima of the specified region after subtraction of the local baseline                                                                    |
|Area Between Inflection Points             |The trapezoidal sums of the spectra between the inflection points (minima of the first derivative).                                                 |
|Empirical FWHM                             |The distance in abscissa units between the points located nearest to one half the distance between the local baseline and the local maximum         |
|Peak Centers                               |The abscissa value of the local maxima the specified region                                                                                         |
|Peak Intensities                           |The local maxima the specified region                                                                                                               |
|Total Area                                 |The trapezoidal sums of the specified region                                                                                                        |