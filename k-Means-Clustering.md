
## Distance Metrics
Vespucci supports the following distance metrics for *k*-means clustering
* [Squared Euclidean](https://en.wikipedia.org/wiki/Euclidean_distance#Squared_Euclidean_distance)
* [Euclidean](https://en.wikipedia.org/wiki/Euclidean_distance)
* [Chebyshev](https://en.wikipedia.org/wiki/Chebyshev_distance)
* [Manhattan](https://en.wikipedia.org/wiki/Taxicab_geometry)

## Initialization Methods
Vespucci supports the following initialization methods, which are used to select the initial centroids for the *k*-means algorithm.

|Method|Description|
|------|-----------|
|Sample Initialization (Forgy)|Select *k* spectra at random to serve as initial centroids |
|Random Partition|Assign each spectrum to a random cluster, then use centroids of random clusters as initial centroids|
|Refined Start (Bradley-Fayyad)| Perform *k*-Means on smaller, random subsamples of data, use centroids of subsample *k*-means as initial centroids|
## Under the Hood
Vespucci uses [mlpack's *k*-means implementation](http://mlpack.org/docs/mlpack-2.0.3/doxygen.php?doc=classmlpack_1_1kmeans_1_1KMeans.html) via the [KMeansWrapper](http://vespucciproject.org/Vespucci-docs/doxygen/class_vespucci_1_1_math_1_1_k_means_wrapper.html) class in the Vespucci library.
## Further Reading
* [*k*-Means Clustering (Wikipedia)](https://en.wikipedia.org/wiki/K-means_clustering)
* [Refined Start (Bradley-Fayyad)](http://people.csail.mit.edu/tieu/notebook/kmeans/15_p600-hamerly.pdf)