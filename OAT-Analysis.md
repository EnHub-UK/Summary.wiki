![](https://github.com/EnHub-UK/Platform/blob/master/public/myFigs/SAc.png)

---

The file [`_Run_w_SA_OAT.sh`](https://github.com/EnHub-UK/Platform/blob/master/myScript/_Workflows/_Run_w_SA_OAT.sh) can be used to perform sensitivity analysis of a number of chosen variables.

These variables must be defined in advance, employing the file [`Run_sh_w_SA_OATvars.R`](https://github.com/EnHub-UK/Platform/blob/master/myScript/_Workflows/Run_sh_w_SA_OATvars.R) which collects data from the list [`Run_w_sa__OAT_vars.csv`](https://github.com/EnHub-UK/Platform/blob/master/myScript/_Workflows/Run_w_sa__OAT_vars.csv).

Once the variables are defined, the script [`_Run_w_SA_OAT.sh`](https://github.com/EnHub-UK/Platform/blob/master/myScript/_Workflows/_Run_w_SA_OAT.sh) specifies the reference archetype to which the analysis will be applied, as well as the size of the parametrisation.

```sh
./myScript/_Workflows/_Run_w_SA_OAT.sh [ref] [size] [max] [dta]
```

---

[Note] In this **workflow**, the resulting _evaluation time_ will be dependent upon _size_ **x** _defined variables_ **+** a _global combination_.