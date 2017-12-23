# R Consortium : ddR with Spark backend

## Analysis
Based on our discussions we have decided to use `sparklyR` for our spark backend. 
The following data structures need to be implemented

- darray
- dframe
- dlist

Currently `sparklyR` only support `data frames`. Based on my experiments so far, we can either use `rddlist` an experimental library created by clark or we could cast all object to `data frame` under the hood. 

The following files would be created to implement a `spark` backend

`zzz.R` will be responsible for initialization of the backend with `.onAttach`. 

`driver.R` contains all logic for the driver code with methods like `do_mapply`, `shutdown` etc. 

`object.R` will contains methods like `get_parts`, `do_collect` and `combine`.

`utils.R`  will contain all the utility methods for handling `rdds`.

`ops.R` will contains the implementations for `rbind`, `cbind`etc. 
