#### Cambridge Housing Model

The following example shows the execution of the implemented `CHM` in EnHub.
For additional examples see the file [`Set_CHModel.R`](https://github.com/EnHub-UK/Platform/blob/master/myScript/Set_CHModel.R).
```r
tbl.CHM.outputArchetype.der <- fnRunCHM(ArchetypeID=id.model)
tbl.CHM.outputArchetype.sub <- tbl.CHM.outputArchetype.der[1:8,1:6])
```
A sankey diagram may be generated to quickly examine the outcome of the function.
```r
var.sankeyDwellingFrame <- drawDwellingInSankey(14,115,-3,105)
drawSankeyDomestic(tbl.CHM.outputArchetype.sub, 
                  var.sankeyDwellingFrame, 0.6, 1000, 
                  paste("Sankey diagram | CHM:",id.toView," EHS:",
                       as.character(tbl.EHS.buildingSet.der$aacode[id.model]),sep=""),
                       "#99A637", "#652770")
```

![](https://github.com/EnHub-UK/Platform/blob/master/public/myFigs/CHM-sankey.png)
--- 

source &#9759; 
> > > Hughes, M., Palmer, J., & Pope, P. (2013). A Guide to The Cambridge Housing Model.