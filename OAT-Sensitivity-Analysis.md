This script will run the simulation of all the created *OAT* IDFs using the _Energy Plus_ **EnHub** protocol.
See more details on the main [file](https://github.com/EnHub-UK/Platform/blob/master/myScript/Run_sh_w_SA_OAT.sh).



### 1. Population 
```sh
     commandPop="./myScript/Run_sh_w_SA_OATa.sh $modelToUse $sizeToUse $typeEval"
     eval $commandPop
     wait
```

### 2. Simulation
```sh
  commandSim="./myScript/Run_sh_w_SA_OATb.sh $modelToUse"
  eval $commandSim
  wait
```

### 3. Analysis
```sh
  commandAna="./myScript/Run_sh_w_SA_OATc.sh $modelToUse $typeEval"
  eval $commandAna
  wait
```