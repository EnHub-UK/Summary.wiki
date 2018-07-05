# Definition of subsets by variables

     subset -> conditioned, according to assumptions, requirements, needs


According to the purpose of the study, a selection of elements can be performed. This makes possible to 
perform an analysis in three different ways:
1. **stock evaluation** : considering all the elements of the dataset
2. **group study** : selecting a subset of the dataset; for example for policy testing
3. **single element** : for studying an specific or general case

For this however, a degree of knowledge regarding the dwelling archetypes found in the sources of information is required.

The command `tbl_df` may be convenient to have a quick glimpse of the existing datasets.
```r
tbl_df(tbl.EHS.combinedSets.der)
tbl_df(tbl.CHMwEHS.expanded.der)
```

It must be noted that the **full** mode must be defined.

     mode -> full


### List of variables

The variable `var.funListAim` contains the possible options to perform the subset by variables or conditions.

     lst.EnHub.TypologyConfigurations
     names(lst.EnHub.TypologyConfigurations)


---

### Examples



### ex.1: All Elements
The function `fnCombineEHSs()` combines the loaded EHS datasets. This is convenient to look at the whole survey data in one go, but is not very efficient to be used iteratively.
```r
tbl.EHS.combinedSetSubset.der <- subset(fnCombineEHSs())
dim(tbl.EHS.combinedSetSubset.der)
```

### ex.2: Analysing and selecting a single element
This example follows the same combination of EHS datasets; however it then restricts the survey data to a single or group of selected archetypes.
```r
tbl.EHS.combinedSetSubset.der <- subset(fnCombineEHSs())
id.model <- 1
tbl.EHS.combinedSetSubset.der <- tbl.EHS.combinedSetSubset.der[id.model,]
dim(tbl.EHS.combinedSetSubset.der)
```



### ex.3: Subset of Elements
In this example, the combined EHS is formed with an additional restriction.
```r
tmp <- subset(fnCombineEHSs(), .agl_floor_area > 10000)
```

Then, the resulting dataset is further reduced by addition 3 constraints: ~type, region and tenure~.
```r
tbl.EHS.combinedSetSubset.der <- fnReducesEHSSubset(tmp,
                opt.DwellingType=as.character(lst.EnHub.TypologyConfigurations[["type"]][1:3,]),
                opt.Region=as.character(lst.EnHub.TypologyConfigurations[["region"]][3,]),
                opt.Tenure=as.character(lst.EnHub.TypologyConfigurations[["tenure"]][2,]))
```

With the smaller data set, it is now possible to investigate a number of selected variables only.
```r
dim(tbl.EHS.combinedSetSubset.der)
tbl.EHS.combinedSetSubset.der[,c('aacode','aagpd1011','aagph1011',
                                  'dwtype8x','.type','.region','tenure4x',
                                  '.agl_floor_area','mainfuel','watersys',
                                  '.occupant_adult','.occupant_child')]
```




### ex.4
```r
dB.EHS.subset <- fnEHS.Subset(subset(dB.EHS.merge.fn(),
                     aagpd1011 > 0 & aagph1011 > 0 &
                     .occupant_adult==4 & .isattic==T & .iscellar==T))
dim(dB.EHS.subset)
dB.EHS.subset; dB.EHS.subset$X    # resulting subset and reference ids
```

### ex.5
```r
     dB.EHS.subset <- fnEHS.Subset(dB.EHS=dB.EHS.merge.fn(),
          opt.DwellingType=as.character(var.funListAim[["type"]][6,]),
          opt.Region=as.character(var.funListAim[["region"]][1,]),
          opt.BuiltAge=as.character(var.funListAim[["ageband"]][9,]),
          opt.Tenure=as.character(var.funListAim[["tenure"]][3,]))
     dim(dB.EHS.subset)
     dB.EHS.subset; dB.EHS.subset$X
```

### ex.6 
a wider subset
```r
dB.EHS.subset <- fnEHS.Subset(dB.EHS=dB.EHS.merge.fn(),
    opt.DwellingType=as.character(var.funListAim[["type"]][4,]),
    opt.Tenure=as.character(var.funListAim[["tenure"]][3,]))
dim(dB.EHS.subset)
data.table::data.table(dB.EHS.subset)
```

### ex.7
first, a subset based on numeric condition: `aagpd1011:weights`
```r
tmp <- subset(dB.EHS.merge.fn(), aagpd1011 > 2900)
```
And then, a subset based on the typology
```r
dB.EHS.subset <- fnEHS.Subset(tmp,
     opt.DwellingType=as.character(var.funListAim[["type"]][4,]),
     opt.Tenure=as.character(var.funListAim[["tenure"]][3,]))

data.table::data.table(dB.EHS.subset)
```

### ex.8
This examples explains the conformation of a subset including the most representative cases of: 
-   detached houses
-   with attic
-   with basement
-   with central Heating
-   tenure: owner occupied
```r
tmp <- subset(fnCombineEHSs(), .isattic == T & .iscellar == T)
tbl.EHS.combinedSetSubset.der <- fnReducesEHSSubset(tmp,
      opt.DwellingType=as.character(lst.EnHub.TypologyConfigurations[["type"]][4,]),
      opt.SpaceHeat=as.character(lst.EnHub.TypologyConfigurations[["spaceheat"]][1,]),
      opt.Tenure=as.character(lst.EnHub.TypologyConfigurations[["tenure"]][2,]))

dim(tbl.EHS.combinedSetSubset.der)
data.table::data.table(tbl.EHS.combinedSetSubset.der)
```






### ex.9 
This examples explains the conformation of a subset including the most representative cases of: 
-  detached houses
-  East Midlands
-  countryside
-  owner occupied
```r
tmp <- subset(fnCombineEHSs())
tbl.EHS.combinedSetSubset.der <- fnReducesEHSSubset(tmp,
      opt.DwellingType=as.character(lst.EnHub.TypologyConfigurations[["type"]][4,]),
      opt.Terrain=as.character(lst.EnHub.TypologyConfigurations[["terrain"]][2,]),
      opt.Region=as.character(lst.EnHub.TypologyConfigurations[["region"]][2,]),
      opt.Tenure=as.character(lst.EnHub.TypologyConfigurations[["tenure"]][2,]))
dim(tbl.EHS.combinedSetSubset.der)
data.table::data.table(tbl.EHS.combinedSetSubset.der)
```


### ex.10
This examples creates a subset based on gas and electricity metrics
```r
tmp <- subset(tbl.CHM.outputs.raw,
              EnergyConsumptionGas>0 &                    
                EnergyConsumptionOil==0 &
                EnergyConsumptionSolid==0 &
                EnergyConsumptionBiomass==0 &
                EnergyConsumptionElectricity>0 &
                EnergyConsumptionRenewable==0 &
                EnergyConsumptionSpaceHeatingmain>0 &
                EnergyConsumptionSpaceHeatingsecondary>=0 &
                EnergyConsumptionWaterHeating>0 &
                EnergyConsumptionSpaceCooling==0 &
                EnergyConsumptionLighting>0 &
                EnergyConsumptionElectricalAppliances>0 &    
                EnergyConsumptionCooking>0 &
                EnergyConsumptionPumpsandfans>=0);
tmp.id <- rownames(tmp)
tbl.EHS.combinedSetSubset.der <- fnCombineEHSs()
tbl.EHS.combinedSetSubset.der <- tbl.EHS.combinedSetSubset.der[tmp.id,]
paste("This subset represents ",
      format(round(dim(tmp)[1] / dim(tbl.CHM.outputs.raw)[1] * 100,1),big.mark=",",scientific=F),
      "% of UK dwelling stock / ")
sample(tbl.EHS.combinedSetSubset.der$aacode,5)
```



### ex.11
This examples reviews statistic indictors of the stock, and then selects a given example.
```r
CHM_Output_Percentage <- read.csv("myData/CHM/CHM_Output_Percentage.csv",
                                  row.names=1)
(avgDwell <- as.data.frame(CHM_Output_Percentage * 16700))
# 16700 is the average energy demand per household
var.sankeyDwellingFrame <- drawDwellingInSankey(14,115,-3,105)
drawSankeyDomestic(avgDwell, var.sankeyDwellingFrame, 0.6, 1000,
                   paste("Sankey Average",sep=""), "darkgray", "darkgray")
colSums(avgDwell)
rowSums(avgDwell)

tmp <- subset(tbl.CHM.outputs.raw,
              EnergyConsumptionGas>11000 & EnergyConsumptionGas<11500 &
                EnergyConsumptionOil>=0 &
                EnergyConsumptionSolid>=0 &
                EnergyConsumptionBiomass>=0 &
                EnergyConsumptionElectricity>4000 & EnergyConsumptionElectricity<4150 &
                EnergyConsumptionRenewable>=0 &
                EnergyConsumptionSpaceHeatingmain>0 &
                EnergyConsumptionSpaceHeatingsecondary>=0 &
                EnergyConsumptionWaterHeating>=0 &
                EnergyConsumptionSpaceCooling>=0 &
                EnergyConsumptionLighting>500 & EnergyConsumptionLighting<550 &
                EnergyConsumptionElectricalAppliances>=0 &
                EnergyConsumptionCooking>=0 &
                EnergyConsumptionPumpsandfans>=0); dim(tmp)[1]

tmp.id <- rownames(tmp)
tbl.EHS.combinedSetSubset.der <- fnCombineEHSs()
tbl.EHS.combinedSetSubset.der <- tbl.EHS.combinedSetSubset.der[tmp.id,]
paste("This subset represents ",
      format(round(dim(tmp)[1] / dim(tbl.CHM.outputs.raw)[1] * 100,2),big.mark=",",scientific=F),
      "% of UK dwelling stock / ")
data.table::data.table(tbl.EHS.combinedSetSubset.der)
```



### ex.12
This examples selects unique cases based on a set of variables : floors, attic, cellar, attach, weight

```r
tbl.EHS.combinedSetSubset.der <- fnCombineEHSs()

unique.tmp <- fnCodeAttachmentSides(tbl.CHMwEHS.expandedEquivalised.der, div=" ::: ")
unique.tmp <- unique.tmp[,c('floors','attic','cellar','attach','weight')]
tmp.id <- NULL

for(i in rownames(unique.tmp)){
  tmp.id.tmp <- subset(tbl.CHMwEHS.expandedEquivalised.der, 
                         .floors == unique.tmp[i,'floors'] &
                         .isattic == unique.tmp[i,'attic'] &
                         .iscellar == unique.tmp[i,'cellar'] &
                         .AttachState == unique.tmp[i,'attach'] &
                         fpfullinc > 0,
                       select = c('HousingCode'))
  tmp.id.tmp <- tmp.id.tmp[sample(dim(tmp.id.tmp)[1],1),]
  tmp.id <- rbind(tmp.id,tmp.id.tmp)
}
tmp.id <- as.integer(unlist(data.frame(tmp.id)))

tbl.EHS.combinedSetSubset.der <- tbl.EHS.combinedSetSubset.der[tmp.id,]
data.table::data.table(tbl.EHS.combinedSetSubset.der)
```

### ex.13
This examples emulates a common example of a _cozy_ house, used in examples elsewhere. It contains: 
 -  terraced house
 -  ~ 80 sqm
 -  2 people
```r
tmp <- subset(fnCombineEHSs(), .agl_floor_area < 85 & .agl_floor_area > 75)
tbl.EHS.combinedSetSubset.der <- fnReducesEHSSubset(tmp,
       opt.DwellingType=as.character(lst.EnHub.TypologyConfigurations[["type"]][6,]),
       opt.Terrain=as.character(lst.EnHub.TypologyConfigurations[["terrain"]][1,]),
       opt.Tenure=as.character(lst.EnHub.TypologyConfigurations[["tenure"]][2,]))

dim(tbl.EHS.combinedSetSubset.der)
data.table::data.table(tbl.EHS.combinedSetSubset.der)
```