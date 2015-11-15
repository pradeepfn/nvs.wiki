### copying the code

Use rsync to copy code between local and remote stampede machine  
`rsync -avtr tacc_phoenix/ pradeepf@stampede.tacc.utexas.edu:/home1/03528/pradeepf/phoenix`

Thr trailin '/' in path, tells rsync to copy the content of the file to destination


### SLURM job script

	#!/bin/bash
	#----------------------------------------------------
	# SLURM job script to run GTC on 
	# TACC's Stampede system.
	#----------------------------------------------------

	#SBATCH -J gtc_pfn              # Job name
	#SBATCH -o gtc_pfn.%j.out       # Name of stdout output file (%j expands to jobId)
	#SBATCH -p development        # Queue name
	#SBATCH -N 3                  # Total number of nodes requested (16 cores/node)
	#SBATCH -n 32                 # Total number of mpi tasks requested
	#SBATCH -t 00:10:00           # Run time (hh:mm:ss) - 1.5 hours

	#SBATCH -A xxxxxxx      # <-- Allocation name to charge job against


	make restartclean
	echo  0 >| notify/gtc.notify
	cp gtc.input.orig gtc.input
	cp phoenix.config.run phoenix.config

	ibrun ./gtc


### Submitting the job

    sbatch slurm.job


### Run on one compute node for debugging

    idev -m 30

### View job queue

    showq -u <username>
    scancel <jobid>


### Note

Encountered some remote copy related issues with the latest mvapich2 (mvapich2/2.1) lib (recent upgrade in stampede). Using intel impi MPI libs instead solved the issue.


### Intel MPU User Manual

https://software.intel.com/sites/default/files/User_Guide_0.pdf