# Detailed program of the workshop


Main topic areas

* [[What's (new) in Iris|#whats-new-in-iris]]
* [[Data management|Program#data-management]]


---


## A. What's (new) in Iris?

### Block A1: Overview of most common Iris functionality, and its hierarchy

##### Data management
* `+databank` package
* `Dater` objects, `+dater` package
* `Series` objects
* `+x13` package
* `NamedMatrix` objects

##### Structural modeling
* `Model` objects
* `Plan` objects
* `Explanatory` objects

##### Time series modeling
* `VAR` and `SVAR` objects
* `Dynafit` objects
* `Armani` objects

##### Reporting 
* `Chartpack` object
* `+rephrase` package

##### Shrinkage estimation utilities
* `Posterior` object
* `SystemProperty`, `SystemPrior`, `SystemPriorWrapper` objects
* `+distribution` package
* `+dummy` package


### Block A2: Fundamental changes in Iris and the reasons behind

* (Almost) everything is an object or a namespace (package)

* New front-end objects to replace older functionality, and the reasons behind

New object | to replace...
---|---
`Series` | `tseries`
`Model`  | `model`
`Plan`   | `plan`
`Explanatory` | `rpteq`
`Dater`  | `dates` functions

* Static constructors

* New front-end namespaces (packages)

New package | to replace
---|---
`+databank` | `db...` functions
`+rephrase` | `+report`
`+x13`      | `x13` functions
`+dater`    | `dates` functions


* Why new implementation of time series?

* Why new implementation of models and simulation plans?

* Why a new reporting package?


###  Block A3: New in-house algorithms

* Kalman filter

* Nonlinear solver: steady state, dynamic simulations

* Time frames in simulation plans

* Posterior simulator

* System priors



## Data management

### Block B1: The concept of databanks and time series in Iris

### Block B2: Importing, downloading, exporting data

### Block B3: Batch processing of data

### Block B4: Time series manipulation, UV filtering, X13


## Empirical time series modeling, dealing with overfitting

### Block C1: Vector autoregressions, dynamic factor models

### Block C2: Shrinkage estimators for VARs

### Block C3: Mixed-frequency models and conditional forecasting

### Block C4: Time-domain and frequency-domain properties



## Structural modeling

#### Block D1: Using Iris preparer to build more complex models

#### Block D2: Nonlinear models - steady state

#### Block D3: Nonlinear models - dynamic simulations

#### Block D4: Bayesian estimation with system priors



