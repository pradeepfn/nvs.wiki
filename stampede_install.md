### Good read on module load on stampede

[slide deck on stampede module load](http://www.cac.cornell.edu/education/training/StampedeJune2013/Envi.pdf)


### Stampede Pre-requisites

netcdf install 

`module load netcdf/4.3.2`  
`module save gtcenv`


### compile code

`module restore gtcenv`    
`make clean`    
`make`    

### debug environment

* Use [idev](https://portal.tacc.utexas.edu/software/idev) tool to create interactive session.  
     `idev -m 30`
* Use login node to compile the code

-----------

### Debug tools

1. DDT (not free)
2. Totalview (not free)


DDT parallel debugged available on Stampede cluster. 

Read the [debugging instructions](https://portal.tacc.utexas.edu/software/ddt) guide.

### Fortran and C binding

It turns out that, ifortran and icc compilers follows ISO C binding. So, 

type(c_ptr) function alloc(vsize, varname, pid, cmtsize) bind(C)

bind(C) part is very important in the intel environment.
