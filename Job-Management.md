**Work in progress**

COMDIRAC job management commands are designed to ease day to day use of the DIRAC Workload Management System. Many of these commands are inspired from cluster batch systems (such as Torque or Slurm).

# Job submission

After [Session Initialization](Client-Installation-and-Configuration#session-initialization), you have a valid local proxy that allows you t oconnect to DIRAC servers.

Let'submit your first COMDIRAC job with the `dsub` command:
```bash
$ dsub /bin/hostname
6723938
```
The `dsub` command has done two things:
* build a JDL formatted file describing your job
* submit this JDL to the DIRAC WMS

When the job is submitted, `dsub` prints its JobID on the terminal.

You can ask the server to print a list of active jobs with the `dstat` command:
```bash
$ dstat
 JobID  Owner JobName    OwnerGroup    JobGroup Site Status       MinorStatus         SubmissionTime    
------- ----- ------- ---------------- -------- ---- ------- ---------------------- ------------------- 
6723938 pgay  Unknown frangrilles_user NoGroup  ANY  Waiting Pilot Agent Submission 2013-10-26 15:44:31 
```

Here, we see the only active job we just submitted described by a list of fields.

If you don't see any job in the list, it is probably because the job we just launched is already finished. Actually, since we sent a fairly short command, it may be finished shortly anyway. To print inactive jobs too, you can add the `-a` option to `dstat`:
```bash
 JobID  Owner JobName    OwnerGroup    JobGroup      Site       Status    MinorStatus       SubmissionTime    
------- ----- ------- ---------------- -------- --------------- ------ ------------------ ------------------- 
6723823 pgay  Unknown frangrilles_user NoGroup   LCG.LPNHE.fr    Done  Execution Complete 2013-10-26 15:39:44 
6723938 pgay  Unknown frangrilles_user NoGroup  LCG.DATAGRID.fr  Done  Execution Complete 2013-10-26 15:44:31 
```
Here, we see a list of recent jobs (10 day by default, but you can change this with the `--jobDate` command line option).

