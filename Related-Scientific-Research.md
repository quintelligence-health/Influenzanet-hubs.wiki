### StreamStory of ILI influence

StreamStory is a multi-scale data analysis tool for multivariate continuously time-varying data streams. It represents the data streams in a qualitative manner using states and transitions. Users can upload their own dataset or use one of the pre-loaded datasets. StreamStory can also be used as a monitoring tool, showing in real-time the state of the monitored process, activity and anomaly detection.

- Preliminary experiments compare the incidence of ILI in Portugal to the weather data (rainfall/humidity/temperature) during a full year (from 2.11.2008 to 21.3.2019) to identify newly defined influenza seasons
- Other experiments compare seasons between countries or ILI definitions within the incidence in one country

This system is under research, build in-house in the context of the PhD of our colleague Luka Stopar at the Institute Jozef Stefan in Ljubljana, research partner of Quintelligence. It is currently available as Open Source under the BSD license.

![StreamStory](https://github.com/joaopitacosta/images/blob/master/StreamStory.png)

### Topological Data Analysis of ILI

Topological Data Analysis applies qualitative methods of topology inferring high-dimensional structure from low-dimensional representations and studying properties of a continuous space by the analysis of a discrete sample of it. The basic technique encodes topological features of a given point cloud by diagrams representing the lifetime of those topological features.

- This approach permits us to compare the behavior of ILI seasons by comparing their encoded topology
- It also permits us to identify periodicity in the data
- We also show the complementary potential of this qualitative method to quantitative methods such as Fourier analysis and dynamical time warping.

This analysis is done over a series of freely available software tools that implement the state-of-the-art algorithms to compute persistent homology [[Ripser](https://github.com/Ripser/ripser) and [Perseus](http://people.maths.ox.ac.uk/nanda/perseus/index.html)], and to calculate persistent landscapes [[persistent landscapes toolbox](https://www.math.upenn.edu/~dlotko/persistenceLandscape.html)] (including the bottleneck distance between two persistence diagrams). 

![TDA](https://github.com/joaopitacosta/images/blob/master/tda.png)

[Read more about the Topological Data Analysis of Influenzanet](http://www.joaopitacosta.eu/influenzalab)

Back to the [Influenzanet Hubs Documentation](https://github.com/quintelligence-health/Influenzanet-hubs/wiki)