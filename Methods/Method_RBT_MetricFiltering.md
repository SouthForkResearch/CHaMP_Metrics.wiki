---
title: " METRIC FILTERING "
group: Methods
---

This method outlines the process by which the River Bathymetry Toolkit (RBT) filters the values of metrics and reports the final numbers

### Inputs
Any metric can be filtered prior to production of final value.

### Output
A filtered metric value.

### Processing Steps

- Individual metrics are reported as dictionaries and filtered this applies to all metrics that produce multiple values (e.g. cross section profiles)  
- For each metric/dictionary the mean and standard deviation is calculated
- Any values found to be greater than 4 standard deviations from the mean are removed from the dictionary  
- The mean and standard deviation are recalculated for the new set of values and reported

### Citation
Bailey, P., Ochoski, N. Pouslen, F.