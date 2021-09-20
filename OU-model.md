U model

---

## Ornstein-Uhlenbeck modeling

These functions build a model of time series as Ornstein-Uhlenbeck processes, which is Brownian motion with a deterministic potential. The OU process is represented by a stochastic ODE:

![f1]

This model looks at the data as a stochastic system with three parts:
1. short-term deterministic periodic behavior in a quadratic potential
2. short-term stochastic behavior governed by a deterministic periodic noise amplitude
3. long-term mean behavior

However, the long-term mean behavior is not essential to the modeling, as we can easily remove it by subtracting a moving-window mean from the time series.

Also, we can model multiple time series together as a multidimensional system by of OU processes that are linearly coupled to one other (and neglecting the long-term mean behavior). For example, the two-dimensional system looks like:

![f2]

![f3]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{d\eta}{dt}=a(t)\eta(t)%2BN(t)\xi(t)%2Bf(\tau)
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{d\eta_1}{dt}=a_1(t)\eta_1(t)%2BN_1(t)\xi_1(t)%2Bb_{12}(t)\Big(\eta_2(t)%2D\eta_1(t)\Big)
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{d\eta_2}{dt}=a_2(t)\eta_2(t)%2BN_2(t)\xi_2(t)%2Bb_{21}(t)\Big(\eta_1(t)%2D\eta_2(t)\Big)



## Functions

#### `ou_params`
compute OU model parameters from data

#### `ou_simulate`
simulate artificial time series using OU model parameters

#### `ou_analyze`
analyze how well the model matches the data