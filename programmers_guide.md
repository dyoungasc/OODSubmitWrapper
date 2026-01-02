# Programmer's Guide

Version 1.0 of OODSubmitWrapper is written as a series of bash scripts
and files that they use. As such, this is more of a prototype for new
functionality than refined functionality.

Both script names and variable names within scripts use snake_case

Some of the scripts make, use, then delete temporary files in the current 
directory. These temporary files are named qfile3, qfile5, etc.

The script special_queues_ood handles restricted access queues.

The scripts in the foo_source_ood directory have a number of functions
* The check_inputs() function lets you verify valid input data.
* default_jobname() generates a job name
* get_limits() lets you set constraints for certain processors, GPUs, etc.
* submit_job() has the actual queue submit command. It inserts information
at the top of the queue error log file, which is helpful to debug failed
jobs.
* These are sourced into qsub_wrapper_ood to set parameters specific 
to each application. 

The templates directory has example templates to install on your 
Open OnDemand server.  These are what users see and edit.


## Integration with Open OnDemand (OOD)

The qsub_wrapper_ood script is a bin_overrides script that is a way to 
customize OOD. bin_overrides is a script called in place of qsub, which can 
take various actions then must call qsub. Example at 
https://osc.github.io/ood-documentation/latest/installation/resource-manager/bin-override-example.html 
configuration described at 
https://osc.github.io/ood-documentation/latest/installation/cluster-config-schema.html?highlight=bin_overrides

We have the mechanism built to put warning messages in a file with a 
name that ends with .warning

Some scripts throw error messages to stdout, which are displayed in
the OOD job composer. It only recognizes one word messages. For example.
0000.ERROR-check_constraints_ood-qfile3-not-found-check-permissions


## User account configuration

qsub_wrapper_ood sees ~/.foo_queue



