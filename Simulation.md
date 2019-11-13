First off, for this basic example, a dwelling archetype is selected.
```r
id.model <- 1
```

A weather file (in Energy Plus format: `EPW`) is referenced.
```r
var.EnHub.weatherFile <-
  fnAssignEPWfile(id.model,lst.EHS.2011.ext$dwelling.and.household.information)
```

And the generated `IDF` is then passed to the argument of the function `fnRunEnergyPlus()` to perform the simulation 
(see [generation of IDF](https://github.com/EnHub-UK/Platform/wiki/Creation-of-Volumetric-Archetypes)).

# simulation of one single archetype

```r
fnRunEnergyPlus(var.idfModelToRun, id.model, var.EnHub.weatherFile)
```

If required, the output table may be directly stored in a `data.frame`.
```r
tbl.Sim.outputs.der <- fnRunEnergyPlus(var.idfModelToRun, id.model,
                                 var.EnHub.weatherFile)
```

To check on the performance of the simulation process, a timer may be attached to the process: `fnChrono()`. The following example shows their application.
```r
fnChrono()

tbl.Sim.outputs.der <-
fnRunEnergyPlus(var.idfModelToRun, id.model, var.EnHub.weatherFile)

fnChrono()
```


# simulation of multiple archetypes
This method applies the function `fnRunEnergyPlus()` repeatedly (see the script [`Run_EnergyPlus.R`](https://github.com/EnHub-UK/Platform/blob/master/myScript/Run_EnergyPlus.R))

```r
# verify previous simulation
stock.sample <- fnCheckIfSimulated(stock.sample, status=T)

# evaluation of chosen elements
invisible(pblapply(stock.sample, fnRunEnergyPlusIteratively, FALSE, 'd'))
```

# stand-alone simulation
![](https://github.com/EnHub-UK/Platform/blob/master/public/myFigs/Tutorial/002.gif)


---

See [Test](https://github.com/EnHub-UK/Platform/wiki/Simulation-Test)
