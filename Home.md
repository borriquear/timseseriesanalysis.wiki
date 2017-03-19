# ARMA for time series characterization 

See T.Mills A concise introduction fr the thory of time series ...  and [statsmodel](http://statsmodels.sourceforge.net/devel/examples/notebooks/generated/tsa_arma.html) from scikits for the code 

The ARMA approach is for modeling stationary time series (ARIMA is for non stationary). Here we deal with the problem of characterizing time series. First, we need to define time series, x_t or (x_1, x+2,....x_T) is a particular realization of a stochastic process. In general a stochastic process is a T dimensional probability distribution 
* realization is a stochastic process what 
* a sample is to a population

If the distribution is joint normally distributed, it would in principle, easy, to characterize the time series using first and secod moments,that is, mean variance and correlation.
We calculate T parameters (E(x_1),E(x_2) ...E(x_T)) plus T parameters (V(x_1),V(x_2) ...V(x_T)) plus T(T-1)/2 parameters cov(x_i _j), i<j.
Note that if normality cannot be assumed we go for linearity, that is x_t = F(x_t-1, t_t,y_t-1) 
We said easy in principle because we have T + T(T+1)/2 parameters to be inferred with only T data points of pour realization. So we need to add new assumptions to solve this estimation problem (finding the momenta that characterize the time series).
The above problem of inferring the parameters(mean, var, cov to characterize the stochastic process) from just one realization is valid iff the process is **ergodic**. The process is ergodic i the momenta of the realization (sample) reachesthe counterpart propulation as the realiztion goesto \inf.
Another important assumption is stationarity or statistical equilibrium. A process is strictly stationary if its properties do not change with the time origin, that is, the joint distribution for t is the same for any lag t + k.
For bivariate, strict stationarity implies that all bivariate distribution do not depend on t but only on the lag k.
cov(x_1, x_1+k) = cov(x_2, x_2+k)...= cov(x_t, x_t+k).
We can define autocovariance as \psi_k=  cov(x_t, x_t-k) and theautocorrelation as \psi_k/\psi_0 (sq root of the produc f the variance).

The autocorrelations considered as a function of k are called **autocorrelation function (ACF)**. Thus,the CAF together with the process mean and variance characterizes the stationary process that describes the evolution of x_k.



1. Example 

`import numpy as np

from scipy import stats

import pandas

import matplotlib.pyplot as plt

import statsmodels.api as sme `
 


