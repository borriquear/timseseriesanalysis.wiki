# ARMA for time series characterization 

See T.Mills A concise introduction for the theory of time series ...  and [statsmodel] for the exercises
(http://statsmodels.sourceforge.net/devel/examples/notebooks/generated/tsa_arma.html) from scikits for the code 
A time series can be seen as a regression problem. A regression tries to predict the value of a variable y from a set of features(inputs/regressors) as in:
y = a_0 + a_1 x_1 + ...+ a_p x_p + \epsilon
Roughly speaking, a time series is a regression in which the features are previous or lagged values of y
y_t = a_0 + a_1 t_t-1 + ...+ a_p y_t-p + \epsilon_y

Crucially, this regression potentially suffers from problems such as
* Multicollinearity
* Autocorrelation
* Non stationarity
* Seasonality

Example: Regression of on lagged values of itself.
```
import random
import statsmodels.api as sm
import statsmodels.formula.api as smf
import matplotlib.pyplot as plt
import seaborn as sns

# Generate or load the time series 
y = np.random.randn(100) + 100 
# DataFrame form pandas to have an index
y = pd.DataFrame(y)
# To shift n periods
y = y.shift(n) 
# To shuffle (scramble) the time series

def shuffle(df, n=1, axis=0):
    df = df.copy()
    for _ in range(n):
       df.apply(np.random.shuffle, axis=axis)
    return df
y = shuffle(y)
# Fit the shuffled data using OLS (typical regression approach)
# replace 0 by the name of the variable if any
mod_lagged = smf.ols('y ~trend + 0', data=y.assign(trend=np.arange(len(y))))
res_lagged = mod_lagged.fit()
print res_lagged.summary()
```
There are several problems with a regression approach for lagged (structured) time series: (A "noisy" should be free of these problems)

1. There is **collinearity** (when two or more predictor variables in a multiple regression model are highly correlated, meaning that one can be linearly predicted from the others with a substantial degree of accuracy) which invalidates the method.
```
# Plot the correlation among the features (regressor). If it is not tv noise they are correlated
sns.heatmap(y.corr())
```
Note that y is a dataframe, to concatenate Series to create a DataFrame 

``
df = pd.DataFrame()
timeseries = pd.Series(image_data[i,j,k])
df = pd.concat([df, timeseries], axis = 1)
``

2. The regressors(features) should converge to 0 for big lags a_i, n-> .. The regression summary (coef) should show that, otherwise the colliniarities are again confounding us.
```
res_lagged.params.drop(['Intercept', 'trend']).plot.bar(rot=0)
plt.ylabel('Coefficient')
sns.despine()
```
3. Autocorrelation (serial correlation)
We study if there is a pattern in the residuals (y - \hat{y} ie the observed minus the expected) of the correlation which are suppose to be white noise. But if there is a correlation between one residual and the next, for example if the residual at time t was above expectation, then the residual at time t+1t is much more likely to be above average as well (e_t >0 implies E(e_{t+1}>0)).
```
# Function res_trend (in house) to plot acf and pacf
tsplot(res_trend.resid, lags=36)
```

Autocorrelation is a problem in regular regressions but ARIMA can deal with it. The basic idea is : if your regression residuals have a clear pattern, then there's clearly some structure in the data that you aren't taking advantage of. If a positive residual today means you'll likely have a positive residual tomorrow. That's pretty much what ARIMA does.

Granger would not be very much proud of the fabric of Brain causalities
> We find it very curious that whereas virtually every textbook on econometric methodology contains explicit warnings of the dangers of autocorrelated errors, this phenomenon crops up so frequently in well-respected applied work. (Granger and Newbold (1974))

The ARMA approach is for modeling stationary time series (ARIMA is for non stationary). Here we deal with the problem of characterizing time series. First, we need to define time series, x_t or (x_1, x+2,....x_T) is a particular realization of a stochastic process. In general, a stochastic process is a T dimensional probability distribution 
* realization is a stochastic process what 
* a sample is to a population

If the distribution is joint normally distributed, it would be, in principle, easy to characterize the time series using first and second moments, that is, mean variance and correlation.
We calculate T parameters (E(x_1),E(x_2) ...E(x_T)) plus T parameters (V(x_1),V(x_2) ...V(x_T)) plus T(T-1)/2 parameters cov(x_i _j), i<j.
Note that if normality cannot be assumed we go for linearity, that is x_t = F(x_t-1, y_t,y_t-1) 
We said easy in principle because we have T + T(T+1)/2 parameters to be inferred with only T data points of our realization. So we need to add new assumptions to solve this estimation problem (finding the momenta that characterize the time series).
The above problem of inferring the parameters(mean, var, cov to characterize the stochastic process) from just one realization is valid iff the process is **ergodic**. The process is ergodic if the momenta of the realization (sample) reaches the counterpart population as the realization goes to \inf or in other words, a toschastic process is random if its statistical properties (such as the theoretical mean and variance of the process) can be deduced from a single, sufficiently long sample (realization) of the process. 

Another important assumption is **stationarity ** or statistical equilibrium. 
A process is strictly stationary if its properties do not change with the time origin, that is, the joint distribution for t is the same for any lag t + k.
For bivariate, strict stationarity implies that all bivariate distribution do not depend on t but only on the lag k.
cov(x_1, x_1+k) = cov(x_2, x_2+k)...= cov(x_t, x_t+k).
We can define autocovariance as \psi_k=  cov(x_t, x_t-k) and the autocorrelation as \psi_k/\psi_0 (sq root of the product of the variance).

**A stochastic process is stationary if its statistical properties, such as the mean value, its moments and variance, will not change over time and it is ergodic if these same statistical properties can be deduced (inferred? is a better term) from one sufficiently long realization or sample.**

The autocorrelations considered as a function of k are called **autocorrelation function (ACF)**. Thus, the ACF together with the process mean and variance characterizes the stationary process that describes the evolution of x_k.
To test for stationarity we can use the augmented **Dickey-Fuller test (ADF)** and is valid in large samples.
Null hypothesis H0: a unit root is present in a time series sample. The alternative hypothesis is usually stationarity or trend-stationarity. 

Loosely speaking, stationarity means here that the mean, variance and intertemporal correlation structure remains constant over time.  The time series has the form x_t= D_t + z_t + e_t, where D_t is the deterministic component (trend, seasonal), z_t the stochastic component and e_t the stationary error process. The test determines whether the stochastic component z_t contains a unit root or is stationary.

Non-stationarities can either come from deterministic changes like trend or seasonal fluctuations (can be removed with detrending), or the stochastic properties of the process (eg the autoregressive process has an unit root) in which case we can take differences in the process. Differencing is the method by Box-Jenkins that created ARIMA (I the process is made stationary by differencing).
The point is that we must distinguish between deterministic trends (cycles) from unit roots or stochastic trends. Augmented Dickey-Fuller is an unit root test 
```
print sm.tsa.adfuller
```
Example: In econometrics in order to characterize the non-stationarities of a process it is habitual to use unit root testing. Unit root testing trie to differentiate between deterministic trends from unit-root or stochastic trends. The augmented dickey fuller (adf) is an unit-root test to study this, importantly Monte Carlo studies have shown tha adf is the most powerful test of all unit root test.  The null hypothesis of the Augmented Dickey-Fuller is that there is a unit root, with the alternative that there is no unit root. If the pvalue is above a critical size, then we cannot reject that there is a unit root (process is non stationary or has stochastic trends).

* Test a null hypothesis of unit root against an alternative of stationarity around a linear trend.
``` tsa.adfuller(endog, regression="ct")[:2] ```
* Test differenced series (eg growth rate) with a Null Hypothesis of random walk with a drift (p<0.001 reject null hypothesis has a unit root) 
``` tsa.adfuller(np.diff(endog), regression="c")[:2] ```
Note that AR processes have ACFs that ‘damp out’, that is, the autocorrelation slows exponentially with the lag, It is sometimes difficult to distinguish between processes of different orders.
__The lag is the memory of the process, the larger the lag the smaller the autocorrelation.
To aid with such discrimination, we may use the partial autocorrelation function (PACF). In general, the correlation of two variables is due to a third variabe that correlates witth he initial two. For example if x_t and x_t+k show high correlation is most likely due to the intervining lags x_t+1 x_t+k-1.

An **AR(p)** process can be described as A
* An ACF which is a combination of dump exponentials and sine waves.
* a PACF that is 0 for lags larger than p (k>p)

In a** MA(q)** process the memory extends over q periods, so observations more than q periods apart are uncorrelated.
The general MA(q) can be written as
x_t = a_t - \theta_1 a_{t-1} - \theta_2 a_{t-2} ....- \theta_q a_{t-q} or x_t = B(\theta)a_t

Note that there is an important _duality _between AR and MA. In AR the ACF is infinite in extent but the PACF cuts off after lag p, while in MA the ACF cuts off after lag q butthe PACF is infinite in extent.

**ARMA** models are combinations of autorregressive and moving average models. For example, the first order ARMA or ARMA(1,1)

x_t - \phi x_{t-1} = a_t - \theta_1 a_{t-1}

The ARMA(p,q) process has the stationarity and invertibility conditions associated with the constituent AR(p) and MA(q) models.

### ARMA model building

To fit an ARMA model to observed time series is to obtain estimates of the unkown parameters, \mu, \sigma^2 and \rho_k. Thanks to the assumption of stationarity and ergodicity, the estimate is straight forward from the sample meand and the sample variance and sample autocorrelation of the realization x_1 ....x_T.
Two methods for ARMA model building
1. The approach to ARMA building consists on matching the sample SACF and SPACF to the theoretical ACF and PACF. 
2. Another method is to choose a model, among candidates that minimises a chosen selection criterion (AIC, BIC).

In the first method, given the time series x_t, we calculate the estimates, including the autocorrelation up to k, \rho_1, \rho_2...\rho_k, with it we can calculate the standard error to calculate the variance of the sequence \rho_1, \rho_2...\rho_k V(r_k) increases monotonically V(r_0) =T^{-1}, V(r_1) =T^{-1}(1+2\rho^2) ...
It is also possible to build a portmanteau statistic based on r_ks (product of the estimate \rho and \sigma from the sample). Q(k) assumed to follow a \chi^2 distribution, thre is no evidence to reject the null hypothesis (time series are random) if P() > 00.05.



1. Example: 
(a) Plot the time series of sunspots from 1700 to 2008 from the sunspots datasets and calculate the ACF and PartialACF. 
(b) Build an ARMA model to fit the data
(a)
```
import numpy as np
from scipy import stats
import pandas
import matplotlib.pyplot as plt
import statsmodels.api as sme 
print sm.datasets.sunspots.NOTE
dta = sm.datasets.sunspots.load_pandas().data
dta.index = pandas.Index(sm.tsa.datetools.dates_from_range('1700', '2008'))
del dta["YEAR"]
dta.plot(figsize=(12,8));
```
(b) We start with an AR(2) or ARMA(2,0)
### (Method 1)
```
arma_mod20 = sm.tsa.ARMA(dta, (2,0)).fit()
print arma_mod20.params
```
Obtaining 2 parameters \phi_1 and \phi_2. For stationarity of AR(2) they must comply with \phi_1 +\phi_2 <1, -\phi_1 +\phi_2 <1 and -1<\phi_2<1.

Similarly for AR(3)
```
arma_mod30 = sm.tsa.ARMA(dta, (3,0)).fit()
```
We can also use the residuals from the fitted model, for example, let us say that we stick to arma_mod30 (smaller BIC and HQIC), to study the goodness of the match model data.

The** durbin_watson **statistic is a test statistic used to detect the presence of autocorrelation (a relationship between values separated from each other by a given time lag) in the residuals (prediction errors) from a regression analysis.  The null hypothesis is that the errors are serially uncorrelated against the alternative that they follow a first order autoregressive process. 

```
resid = arma_mod30.resid.values
d = sm.stats.durbin_watson(resid)
```
d is approximately equal to 2(1 − r), where r is the sample autocorrelation of the residuals, d = 2 indicates no autocorrelation. If the dw statistic is substantially less than 2, there is evidence of positive serial correlation.
In the sunspot data set d=1.9 , therefore no autocorrelation. Additionally we can double check testing whether the residuls (a sample) differs from a normal distribution.
``` 
k,p = scipy.stats.normaltest(resid)
```


### (Method 2)
More importanly, the sm.tsa.ARMA(dta, (p,q)).fit() returns information criteria for model selection based onthe goodnes of the fit: AIC (Akaike), BIC and HQIC (Hannan QuinnInformation Criterion). Note that note that HQC and BIC are  estimator of Kullback–Leibler divergence but AIC is not. But AIC, contrary to BIC andHQIC is asymptotically efficient.
``` print arma_modpq.aic, arma_mod20.bic, arma_mod20.hqic ```
The model with the lowest AIC (BIC) is preferred, it minimizes information loss.

It is also possible to ask for the optimal order in AR
``` 
# ic : str {‘aic’,’bic’,’hqic’,’t-stat’}
bestlag = statsmodels.tsa.ar_model.AR.select_order(maxlag, ic, trend='c', method='mle')
# Best lag according to ic
```

## Forecasting
We can test how good our model is in dynamic prediction
```
predict_sunspots = arma_mod30.predict('1990', '2012', dynamic=True)
print predict_sunspots
ax = dta.ix['1950':].plot(figsize=(12,8))
ax = predict_sunspots.plot(ax=ax, style='r--', label='Dynamic Prediction');
ax.legend();
ax.axis((-20.0, 38.0, -4.0, 200.0));
# Calculate the meandeviationbetween the forecasting and the actual sample
def mean_forecast_err(y, yhat):
    return y.sub(yhat).mean()
mean_forecast_err(dta.SUNACTIVITY, predict_sunspots)
```
sigue at https://tomaugspurger.github.io/modern-7-timeseries.html

### Vector autorregressive models (VAR) 

Study the relationships among multiple time series rather than just 1. We are interested in modeling a TxK time series, T is the number of observations and K the variables. VAR is one possible way to estimate the  relationships between the time series and their lagged values. Specifically, the model VAR is Y_t = A_1Y_{t-1} + ...+A_kY_{t-k} + e_t, where the A_i are square matrices and the error is normally distributed and uncorrelated over time. 
The model can be estimated using MLE or OLS. In addition to estimation we are interested in statistical tests (whiteness and normality of residuals, Granger causality), lag-order selection or forecast error.

Example: 
Estimate a VAR model
```
import pandas as pd
mdata = sm.datasets.macrodata.load_pandas().data
# Get variables of interest
mdata = mdata[['realgdp','realcons','realinv']]
# Take log of the differences, remove nans
data = np.log(mdata).diff().dropna()
# Build a VAR model
model = VAR(mdata)
# The actual estimation can be done in 2 ways. First, calling the fit method with the desired lag order. Second, calling the model select a lag order based on a standard information criterion (see below):
results = model.fit(2)
results.summary()
results.plot()
results.plot_acorr()
# To choose the lag order, rather than assuming a value (2) we need to use likelihood test or informational criterion.
# Calculate the AIC, BIC, HQIC the minimum values of the criterion gives the order. Note that the criteria can be minimum for different lags, for example bic for larg order 2 and bic fro lag order 5 etc
model.select_order(15)
# We can fit the model now with the lar order that bic calculated
results = model.fit(maxlags=15, ic='aic')
```
A number of different methods are provided to carry out hypothesis tests about the model results and also the validity of the model assumptions (normality, whiteness / “iid-ness” of errors, etc.).
To test **Granger causality** performing a F-test
```
results.test_causality('realgdp', ['realinv', 'realcons'], kind='f')
# H_0: ['realinv', 'realcons'] do not Granger-cause realgdp
# Conclusion: reject H_0 at 5.00% significance level
```

To test Normality
To test whiteness/iid-ness of errors 