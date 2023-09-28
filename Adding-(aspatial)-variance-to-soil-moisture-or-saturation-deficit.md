### Adding within patch (aspatial) variance to soil moisture

**Purpose:** Used to account for the effect of sub-patch scale variance in soil moisture on decomposition, denitrification and nitrification estimates. (eg. hot-spots). See (and cite) Tague 2009, Biogeochemistry for an application    


**Approach:** Denitrification, nitrification and decomposition flux estimation routines all use a moisture scalar, that adjusts estimates by available soil water. When an estimate of soil moisture standard deviation is available, estimates of these fluxes are computed by integrating over a normal distribution of soil moisture given the current mean soil moisture and standard deviation. Standard deviation is computed as a function of mean soil moisture (theta) using a second order polynomial (consistent with many observed measure of fine-scale moisture mean-variance relationships - see Tague et al (), WRR).    
We use two optional soil type parameters (added to the bottom of the soil definition file) to define this relationship and compute soil moisture standard deviation as    
std = theta_mean_std_p1 * theta + theta_mean_std_p2 * theta **2    
Note that these parameters are initialized to zero, which effectively turns off soil moisture variance. (std = 0.0).

**OPTIONAL PARAMETERS:** include in the soil definition file. Format:    
0.0 theta_mean_std_p1    
0.0 theta_mean_std_p2 

   
### Adding (aspatial) variance to saturation deficit

**Purpose:** Used to account for the effect of sub-patch scale variance in water table (saturation deficit) depth on computation of subsurface lateral fluxes and return flow estimates (saturation excess).
    
**Approach:** A worldfile variable defines the standard deviation (stdev) (in m) for each patch. In patch routines, compute_varbased_flow and compute_varbased_return_flow, this standard deviation is used in the computation of lateral flux out and return flow respectively. If standard deviation is non-zero, then flux estimate are computed by integration of a discretized normal distribution with mean equal to current saturation deficit and standard deviation defined by std. Std is constant through time. Here we are assuming that fine (subpatch) scale topographic variation leads to the variance in water table depth and does not change with time (unlike soil moisture (theta) variance which changes with soil moisture). Using the -stdev flag on the command line is used to trigger this - and will cause an extra line (stdev ) in the worldfile to be read. The -stdev command line flag also requires a scale factor which will multiply the stdev value from the worldfile. This can be used to perform sensitivity analysis on stdev.

**OPTIONAL PARAMETERS:** none

**STATE VARIABLES:** include in the worldfile. Format:    
worldfile state variable name: stdev    
placed immediately after the state variable m (or m_par) and before the state variable rz_storage; note that the flag -stdev must be included on the command line for this to be read correctly

**RHESSys COMMAND LINE FORMAT:** -stdev scale_factor_value (i.e. -stdev 1.0)