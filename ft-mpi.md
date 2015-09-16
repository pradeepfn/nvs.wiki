UFML is a Open-MPI branch that implements fault tolerance MPI semantics. We use this implementation for
Phoenix online recovery implementation.

Get the ULFM code from [here](https://bitbucket.org/icldistcomp/ulfm)

The initial website and user guide for the project : 
 http://www.open-mpi.org/~jjhursey/projects/ft-open-mpi/  
 https://svn.mpi-forum.org/trac/mpi-forum-web/wiki/User_Level_Failure_Mitigation_examples
 
The new site of the project:  
 http://fault-tolerance.org/ulfm/ulfm-setup/



The slide contains good introduction to ULFM - (http://www.mcs.anl.gov/~wbland/slides/2014-02-10_LLNL_MPI4FT_Presentation.pdf)
###Running FT MPI application

`mpirun -np 8 -am ft-enable-mpi ./test`