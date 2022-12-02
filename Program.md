# Detailed program of the workshop

### Block A: Overview of most common Iris functionality, and its hierarchy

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


### Block B: Fundamental changes in Iris

> * (Almost) everything is an object or a namespace (package)
>
> * New front-end objects to replace older functionality, and the reasons behind
>
> New object | to replace...
> ---|---
> `Series` | `tseries`
> `Model`  | `model`
> `Plan`   | `plan`
> `Explanatory` | `rpteq`
> `Dater
>
> * Static constructors
>
> * New front-end namespaces (packages)

New package | to replace
---|---
`+databank` | `db...` functions
`+rephrase` | `+report`
`+x13`.     | `x13` function
`+D


### Block B



