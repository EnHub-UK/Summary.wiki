First off, for this basic example, a dwelling archetype is selected.
```r
id.model <- 1
```

A weather file (in Energy Plus format: `EPW`) is referenced.
```r
(var.EnHub.weatherFile <- 
      as.character(tbl.ONS.Region.ref$epw[tbl.ONS.Region.ref$Regions ==
      as.character(tbl.EHS.buildingSet.der$.region[id.model])]))
```

And the generated `IDF` is then passed to the argument of the function `fnRunEnergyPlus()` to perform the simulation 
(see [generation of IDF](https://github.com/EnHub-UK/Platform/wiki/Creation-of-Volumetric-Archetypes)).

# simulation of one single archetype

```r
fnRunEnergyPlus(var.idfModelToRun, id.model, var.EnHub.weatherFile, .Platform$OS.type)
```

If required, the output table may be directly stored in a `data.frame`.
```r
tbl.Sim.outputs.der <- fnRunEnergyPlus(var.idfModelToRun, id.model,
                                 var.EnHub.weatherFile, .Platform$OS.type)
```

To check on the performance of the simulation process, a couple of parameters may be attached to the process: `proc.time()` and `progress.bar`. The following example shows their application.
```r
ptm <- proc.time()
opb <- pboptions(type="txt", title="UK SET simulation")
fnRunEnergyPlus(var.idfModelToRun, id.model, var.EnHub.weatherFile, .Platform$OS.type)
fnDisplaySimulationUsedTime(proc.time(), ptm); rm(ptm);
```


# simulation of multiple archetypes
This method applies the function `fnRunEnergyPlus()` repeatedly (see the script [`Run_EnergyPlus.R`](https://github.com/EnHub-UK/Platform/blob/master/myScript/Run_EnergyPlus.R))

```r
ptm <- proc.time()
  opb <- pboptions(type="txt", title="UK SET simulation")
      invisible(pblapply(1:10, fnRunEnergyPlusIteratively, F))
fnDisplaySimulationUsedTime(proc.time(), ptm); rm(ptm);
```

# stand-alone simulation
![](https://github.com/EnHub-UK/Platform/blob/master/public/myFigs/Tutorial/002.gif)


---

See [Test](https://github.com/EnHub-UK/Platform/wiki/Simulation-Test)
