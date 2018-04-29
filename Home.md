Welcome to the Cluster-detection wiki!
# **Introduction**
This tool detects clusters of points based on their spatial and temporal characteristics using Knox index.
Events related to crime and health (such as crime hot spots and epidemic outbreaks) have always been of interest to the public, as they guide decisions on where individuals choose to live, work and visit. Moreover, the current “information age” in which we live makes this information more accessible than ever. In this regard, Geographic Information Systems present themselves as useful tools for analyzing the space and time aspects of crime and health events.
# **Theoretical Background**
The aim of point pattern analysis is to determine whether there is a tendency of events to exhibit a systematic pattern over an area as opposed to being randomly distributed. This leads to three general distribution patterns, that is, random (any point is equally likely to occur at any location and the position of any point is not affected by the position of any other point), uniform (every point is as far from all of its neighbors as possible) and clustered (many points are concentrated close together, and large areas that contain very few, if any, points) (Root, 2011). 
Incorporating the temporal dimension into point pattern analysis leads to spatio-temporal point pattern analysis, whose aim is to check whether events cluster in space as well as time. A useful concept used in spatio-temporal pattern analysis is that of complete spatio-temporal randomness (CSTR) which refers to the absence of structure in space as well as in time (Root, 2011). For statistical testing, CSTR is usually taken as the null hypothesis (H0) and space-time clustering taken as the alternative hypothesis (H1).
The Knox index is one of the tests used for detecting space-time interaction. For n events (with n(n-1)/2 possible pairs) it can be computed as follows:
* Find, for each pair, their distance in both space and time;
* Decide on thresholds (near or far) for time and distance. Examples of thresholds include mean, median or user-defined values;
* Develop a two by two contingency table comparing distance and time. This table consists of the values for the observed frequencies and the computed expected frequencies;
* Use a Chi-square statistic (with one degree of freedom) to measure the difference between the observed number of pairs against the expected number of pairs in each cell.

The interaction between space and time tends to be compounded when calculating the Chi-square statistic, for example the Chi-square statistic tends to get larger with increasing sample size, a condition that would normally not be true with independent observations. This implies that, for the Knox index, the assumptions of the Chi-square statistic are inappropriate and inaccurate. In such instances, Monte Carlo simulation-based hypothesis testing is required, which may be performed as follows (Levine, 2015; Tango, 2010):

* Calculate the values of the Chi-square statistic (Chi observed) based on the observed data as usual;
* Calculate the Chi-square statistic for a number of data sets simulated under null hypothesis conditions i.e. no clustering;
* Compute percentiles for the simulated Chi-square statistic values;
* Compare the Chi(observed) value with a percentile corresponding to a particular significance level.
# **Deploying the Custom Python Script Tool in ArcGIS**
![spatio-temporal cluster arcpy](https://github.com/lealemseyoum/Cluster-detection/blob/master/img/knox.png)
* _Input feature_ – the input table (dBase format) or feature class (shapefile or geodatabase feature class) containing the point events
* _X field_ – the field containing the x-coordinates of the events. It is recommended to use projected (Cartesian) coordinates
* _Y field_ – the field containing the y-coordinates of the events. It is recommended to use projected (Cartesian) coordinates
* _Time field_ – the field containing the temporal information about the point events. Time must be measured as an integer or float variable. Formatted dates such as 11/06/01 or July 30, 2002 are not accepted. Supported units include hours, days, weeks, months and years.
* _ID field_ – the field containing unique identifiers for the records contained in the input feature
Number of iterations – the field containing the number of random Monte Carlo simulations to be performed. Only integer values are accepted.
# **References**
Levine, N. (2015) CrimeStat: A Spatial Statistics Program for the Analysis of Crime Incident Locations (v 4.02) User Manual, Ned Levine & Associates, Houston.
Root, E. D. (2011) Introduction to Quantitative Methods Lecture Notes, University of Colorado, unpublished. 
Tango, T. (2010) Statistical Methods for Disease Clustering, Springer, New York.







