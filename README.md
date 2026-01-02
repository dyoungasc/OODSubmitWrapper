# OODSubmitWrapper

OODSubmitWrapper is an open source ease-of-use add on to Open OnDemand.
It makes the required format for template files simpler for end users
to generate.

It includes a queue submit wrapper and the associated template files. 
It's intent is to make submitting jobs through the job composer simpler 
by removing the requirement to put #PBS directives in the template file.

Default template example
```
#PBS -N watercomG16
#PBS -l walltime=1:00:00
#PBS -l select=ncpus=2:mpiprocs=2:mem=2000mb
#PBS -j oe
#PBS -q small
#PBS -S /bin/bash
#PBS -r n
#PBS -M dyoung@foo.edu
#PBS -m ae

# Adapted from
#   https://github.com/OSC/osc-ood-config/tree/5440c0c2f3e3d337df1b0306c9e9d5b80f97a7e4/ondemand.osc.edu/apps/myjobs/templates/Basic_Gaussian_Owens

# PBS_O_WORKDIR refers to the directory from which the job was submitted.

# Print verbose details as the job script executes.
set echo
set verbose
# Print verbose details on the job's queuing.
qstat -f $PBS_JOBID

#
# The following lines set up the Gaussian environment
#
source /apps/profiles/modules_bar.sh.dyn
module load gaussian/g16c01_avx2
#
# Move to the directory where the job was submitted
#
#cd $TMPDIR
cd $PBS_O_WORKDIR
#
# Run Gaussian
#
g16 <water.com >water.log
ls -al
#
```

OODSubmitWrapper template for the same job.
```
# These are examples of all possible input flags
# Rows beginning with # are ignored
# foo_source is mandatory for all scripts

# REQUIRED - unless set in .foo_queue
foo_source=rungaussian
# Set the name of the Gaussian input file as foo_input1
foo_input1=MY_GAUSSIAN_INPUT_FILE
foo_queue_name=small
foo_job_dir=/home/MY_ACCOUNT/MY_DIRECTORY

# OPTIONAL
# Gaussian optionally uses foo_input2 as the output file name
#foo_input2=water.log
# foo_num_cpus is actually number of physical CPU cores
#foo_num_cpus=2
#foo_memory=2gb
#foo_start_time=SOONEST
#foo_job_name=waterG16
#foo_queue_email=ae
# foo_cpu_time is actually max wall time
#foo_cpu_time=1:00:00
#foo_cluster=milan
#foo_gpu=NA
```

The original 1.0.0 build of this is a series of bash scripts. This is more like 
a prototype for a new piece of software than a refined piece of software.

It was originally implemented for PBS Pro qsub only.

It was originally implemented for a single HPC system, but this version 
has been generalized with a site customization process.


## Installation

See the INSTALL.md file.  


## Version numbering

The version number follows the semantic format
X.Y.Z   (i.e. 1.0.0)
* Bug fixes that don't add, delete, or alter functionality should increment Z
* Changes that add functionality without deleting or altering existing 
functionality should increment Y and set Z to zero
* Changes that remove or modify existing functionality, or are a major 
refactoring (i.e. rewrite in a different language, or internally restructured) 
should increment X and set Y & Z to zero. Changes that add or remove 
prerequisites should also increment X and set Y & Z to zero.

The following table is planned to be a live document.
OODSubmitWrapper    OOD tested    PBS Pro tested    OpenPBS tested 
1.0.0               3.1.4         2024.1.2          ADD LATER


## Administrative items

OODSubmitWrapper was originally created at the Alabama Supercomputer Center. 
The creator's only goal is to support this center. OODSubmitWrapper is 
being put out public domain for the benefit of other Open OnDemand 
installations. The creators of this program welcome other people 
contributing to the project, taking lead roles in the project, or making 
derivative works.

More information about the architecture is in the document programmers_guide.md

OODSubmitWrapper is licensed under the same MIT license that Open OnDemand 
cites. The intent is to ensure that Open OnDemand and OODSubmitWrapper are 
always legally compatible and available to the same organizations in the 
same way. OODSubmitWrapper is intended to be both legally and functionally 
an extension of Open OnDemand.  The full text is in the file license.txt 

