## General workflow for accurate unit-cell fitting

`PeakPo` provides tools to conduct accurate phase identification, peak assignments, and unit-cell fitting.  They are distributed in different taps.  However, you can maximize their capabilities by following the workflow below.

### 1. JCPDS tweak

Try to achieve the best alignment between the expected peak positions from JCPDS and your observed lines by tweaking the b/a, c/a, and V0 in the `JCPDS2` tab.  This is perhaps the most critical step for the successful unit-cell fitting in `PeakPo`.

### 2. Peak fitting 

Once you have a good tweaks, the information can be carried over to peak fitting.  As you will see, you can use the tweaked peak positions as starting values for peak fitting.  Additional benefit here is that Miller indices will be also stored during peak fitting.  This will be ultimately transferred to unit-cell fitting.  

### 3. Unit-cell fitting

Once you finish the two steps above, you can now provide complete information to unit-cell fitting function in `PeakPo`.  In UCFit, you can decide which peaks to include and which peaks to exclude.  Also, you get advanced statistics of fitting.  This information is particularly useful to identify error sources in unit-cell fitting.  