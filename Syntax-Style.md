
### Name of variables and prefixes

```tbl``` &rarr; table, usually a summary

```lst```  &rarr; list or dictionary object

```var``` &rarr; variable

```mtx``` &rarr; matrix

```.is``` &rarr; flag, used for workflow control

```path``` &rarr; folder definition


### Modifiers and suffixes

```raw``` &rarr; raw data from data sources

```der``` &rarr; derived data (mined, cleaned, combined)

```book``` &rarr; reference value or object

```svy``` &rarr; survey data derived with corresponding weights

```ref``` &rarr; reference table from standards, manuals and books

```melt``` &rarr; derived and edited, usually employed for plotting


### Subtypes and indicators

```_units``` &rarr; used to differentiate auxiliary objects

```_ptc``` &rarr; indicates percentage object


### Syntax convention
##### (camelback coding style)

objects: ```object.Origin.Name.modifier```

functions: ```fnActonSomething```

plotting: ```drawForSomething```

counters: ```i```,```j```,```k```

<br/>

#### example:
+ tbl.EHS.Building.raw

  >stands for a `table` formed with `EHS` data, particularly the `building`-related section, as is presented in the original data set, i.e. `raw`.
