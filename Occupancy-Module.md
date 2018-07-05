The following __pseudo-code__ summarises the steps taken to emulate occupancy profiles, and to include additional parameters that (may) affect them.

1. extract profile from national average daily profiles
 
   <img src="https://latex.codecogs.com/svg.latex?\inline&space;\bg_black&space;\fn_phv&space;$M_{n}$&space;$\leftarrow$&space;extract(data:&space;average&space;usage);&space;$n$&space;elements" title="$M_{n}$ $\leftarrow$ extract(data: average usage); $n$ elements" />

2. extract representative household parameters
  
   <img src="https://latex.codecogs.com/svg.latex?\inline&space;\bg_black&space;\fn_phv&space;$Hh_{p}$&space;$\leftarrow$&space;extract(data:&space;household);&space;$p$&space;population" title="$Hh_{p}$ $\leftarrow$ extract(data: household); $p$ population" />

3. assign a probabilistic function to each profile
   based on average daily usage
  
   <img src="https://latex.codecogs.com/svg.latex?\inline&space;\bg_black&space;\fn_phv&space;$d_{n}$&space;$\leftarrow$&space;$P(M_{n})$" title="$d_{n}$ $\leftarrow$ $P(M_{n})$" />

4. create random profile based on p-function for
   a given period

   loop:<br/>
   <img src="https://latex.codecogs.com/svg.latex?\fn_phv&space;for&space;$i$:=1&space;to&space;1016&space;do" title="for $i$:=1 to 1016 do" /><br/>
   <img src="https://latex.codecogs.com/svg.latex?\fn_phv&space;for&space;$j$:=1&space;to&space;$n$&space;do" title="for $j$:=1 to $n$ do" /><br/>
   <img src="https://latex.codecogs.com/svg.latex?\fn_phv&space;for&space;$k$:=1&space;to&space;365&space;do" title="for $k$:=1 to 365 do" /><br/>
   <img src="https://latex.codecogs.com/svg.latex?\fn_phv&space;randomise($Hh_{i},d_{jk}$)" title="randomise($Hh_{i},d_{jk}$)" />