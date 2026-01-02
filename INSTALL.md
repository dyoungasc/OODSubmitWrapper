# Installation Guide

OODSubmitWrapper is an ease-of-use add on to Open OnDemand.
It makes the required format for template files simpler for end users
to generate.

This document covers the installation of the OODSubmitWrapper software.

## General process

Put files in the appropriate directories on your system.
* The files in /scripts and /scripts/foo_source_ood need to be in a
directory on a shared drive visible to all nodes in the cluster.
* The subdirectories under templates go in the templates directory
on your Open OnDemand server. You probably won't use all of them.
For a minimal install, just use run_script_omp and run_script_mpi

Change naming to match your system.
* Change the BAR or bar cluster names.
* Change the foo.edu domain names.
* Change the foo variable names.

Configure environment
* The directory /scripts (or what you replaced it with) has to be in the
default PATH list.
* The clusters.d yml file needs to be configured on the OOD server.
* Edit the qsub commands in the files in foo_source_ood, print_prologue_ood, 
qsub_wrapper_ood, and set_limits_ood
* Edit check_constraints_ood to recognize correct values and ranges for
your system.
* Update qquery_ood and set_queue_ood and special_queues_ood to recognize 
your queue names.

If NOT using the PBS queue system
* Change the qsub commands to sbatch, etc in the files
in foo_source_ood, print_prologue_ood, qsub_wrapper_ood, and set_limits_ood
* Update the constraints_to_pbs_ood script
* Change the qstat command in set_queue_ood
* Update cp_ofile_ood to recognize your queue system error log file naming,
if the queue system requires it to be copied back to the user's submit directory.
* Update the time and memory formatting in qquery_ood


## Updating the clusters.d yml file

Calls to qsub are replaced by calls to qsub_wrapper_ood because of the 
following edit to the bin_overrides in bar.yml. Note that the hostname lines 
may have to change if the hostname command gives IB and ethernet in a 
different order. 

```
# /etc/ood/config/clusters.d/bar.yml
---
v2:
  metadata:
    title: "BAR"
  login:
    host: "barlogin1.foo.edu"
  job:
    adapter: "pbspro"
    host: "bar-pbs1.foo.edu"
    exec: "/sysopt/pbs"
    bin_overrides:
      qsub: "/scripts/qsub_wrapper_ood"
      # qsub: "/usr/local/bin/qsub"
      # qselect: ""
      # qstat: ""
      # qhold: ""
      # qrls: ""
      # qdel: ""
  batch_connect:
    basic:
      script_wrapper: |
        module purge
        %s

      set_host: "host=$(hostname -A | awk '{print $2}')"
   vnc:
     script_wrapper: |
       module purge
       export PATH="/usr/local/turbovnc/bin:$PATH"
       export WEBSOCKIFY_CMD="/usr/local/websockify/run"
       %s
     set_host: "host=$(hostname -A | awk '{print $2}')"
```


## Configuring names

Change "foo" to something representing your organization.

Change "BAR" to the name of your HPC system.

Change the foo.edu server names to match your installation.

Change the qsub: path to match your system configuration.


## Configuring templates

The default template is in 
/var/www/ood/apps/sys/myjobs/example_templates/default and configured by 
manifest.yml This was automatically overridden we put our locally made 
template files in /etc/ood/config/apps/myjobs/templates/default along 
with matching manifest.yml files. In manifest.yml name: and notes: can be 
multi-word, script: can not. 

The templates directory has a bunch of example templates for the 
easier to uses ones with this OOD add on.


## Configuring user accounts

Update the file DOTfoo_queue for your queue names

Copy this to every user's account as ~/.foo_queue

If a value is lableed PROMPT in .foo_queue that means that the value
must be obtained from the template file, or its default.
If a value is set to something else in .foo_queue then the value in
.foo_queue will be used.


