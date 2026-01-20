# Installation Guide

OODSubmitWrapper is an ease-of-use add on to Open OnDemand.
It makes the required format for template files simpler for end users
to generate.

This document covers the installation of the OODSubmitWrapper software.


## General process

Configure site naming to match the name of your institution and cluster.

Put files in the appropriate directories on your HPC system and 
Open OnDemand server.

Edit scripts for your preferred queue submit flags

Configure OOD 

If NOT using the PBS Pro queue system, customize the scripts for your
queue system.


## Configuring site and cluster names

When you download the scripts, they are written for your university
domain name to be foo.edu and your HPC system to be named beowulf.
The site_customization script lets you change these to match your 
institution.

Edit the site_customization script.

There are four variables at the top of the script to edit.
```bash
domain_name="uni.edu"    # instead of foo.edu
short_org_name="uni"     # instead of foo
cluster_name_lc="beowulf"   # instead of bar lower case
cluster_name_uc="BEOWULF"   # instead of BAR upper case
```

Note that these should not have spaces in them, and some special
characters may break the scripts.

Change "foo" to something representing your organization.

Change "BAR" to the name of your HPC system.

Change the foo.edu server names to match your installation.

Change the qsub: path to match your system configuration.

Then run ./site_customization


## Put files in the appropriate directories on your system.

The files in scripts and scripts/foo_source_ood need to be in a
directory on a shared drive visible to all nodes in the cluster.
On our system, it is /scripts, but it might be something like
/shared/bin on your HPC system.

The subdirectories under templates go in the templates directory
on your Open OnDemand server. You probably won't use all of them.
For a minimal install, just use run_script_omp and run_script_mpi


## Configure the environment

The directory scripts (or what you replaced it with) has to be in the
default PATH list.

The clusters.d yml file needs to be configured on the OOD server.

Edit the qsub commands in the files in foo_source_ood, print_prologue_ood, 
qsub_wrapper_ood, and set_limits_ood

Edit check_constraints_ood to recognize correct values and ranges for
your system.

Update qquery_ood and set_queue_ood and special_queues_ood to recognize 
your queue names.


## Customize the scripts for your queue system

The initial release of OODSubmitWrapper has scripts configured for
a PBS Pro queue system. If you are using some other queue system,
here are the scripts that need to be edited accordingly.

* Change the qsub commands to sbatch, etc in the files
in the directory foo_source_ood
* Update the files print_prologue_ood, qsub_wrapper_ood, and set_limits_ood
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


