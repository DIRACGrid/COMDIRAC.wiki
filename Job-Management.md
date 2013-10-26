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
* submit this JDL to the DIRAC WMS, along with needed files (executable, eventually input sanbox, ...)

When the job is submitted, `dsub` prints its JobID on the terminal.

You can ask the server to print a list of active jobs with the `dstat` command:
```bash
$ dstat
 JobID  Owner JobName    OwnerGroup    JobGroup Site Status       MinorStatus         SubmissionTime    
------- ----- ------- ---------------- -------- ---- ------- ---------------------- ------------------- 
6723938 pgay  Unknown frangrilles_user NoGroup  ANY  Waiting Pilot Agent Submission 2013-10-26 15:44:31 
```

Here, we see the only active job we just submitted described by a list of fields.

If you don't see any job in the list, it is probably because the job we just launched is already finished. Actually, since we sent a fairly simple command, it may be finished shortly anyway. To print inactive jobs too, you can add the `-a` option to `dstat`:
```bash
 JobID  Owner JobName    OwnerGroup    JobGroup      Site       Status    MinorStatus       SubmissionTime    
------- ----- ------- ---------------- -------- --------------- ------ ------------------ ------------------- 
6723823 pgay  Unknown frangrilles_user NoGroup   LCG.LPNHE.fr    Done  Execution Complete 2013-10-26 15:39:44 
6723938 pgay  Unknown frangrilles_user NoGroup  LCG.DATAGRID.fr  Done  Execution Complete 2013-10-26 15:44:31 
```
Here, we see a list of recent jobs (10 day by default, but you can change this with the `--jobDate` command line option).

Back to the `dsub` command. In the previous example, we used `/bin/hostname` as an argument. The first argument to `dsub` is the executable, optionnally followed by executable's arguments. There are a few things to note about the executable and its arguments:
* `dsub` will send executable file within the InpusSandbox if it is a relative path (not beginning wuth `/`), or if the `--ForceExecUpload` flag is used. Otherwise, an absolute path indicates that the (eventually) locally present command will be used on the Grid Worker Node.
* You may want to issue a command with arguments that begin with `-` ot `--`. Without precaution, `dsub` will try to parse them as its own arguments. To avoid this, you can place `--` alone before the executable's options on the commandline. Example:
```bash
$ dsub /bin/hostname -f
Error when parsing command line arguments: option -f not recognized 
  Submit jobs to DIRAC WMS
Usage:
  dsub [option|cfgfile] [executable [--] [arguments...]]
Arguments:
... snip ...
$ 
$ 
$ 
$ dsub /bin/hostname -- -f
6726366
```
* in case you don't supply an executable as an arguement on the command line, `dsub` will read a scritp content on the standard input:
```bash
$ dsub
echo Hello from `/bin/hostname -f`
... finish with <Ctrl+D> ...
6728192
```

There are many options to the `dsub` command. Most usefull are probably `--JobName` and `--JobGroup`, `--Site` and `--Parametric`. As usual, you can check all available options by issuing the commande `dsub -h`.

You can also specify your own JDL file (or even inline) with the `--JDL` option. Additionnally, if the default generated DJL doesn't fit your needs, you can customize it by placing your own version in your COMDIRAC configuration file profile with the `jdl` variable. Here is an example where all jobs submitted will require ten hours maximum CPU time by default:
```ini
[frangrilles_user]
group_name = frangrilles_user
jdl = [CPUTime = 36000; OutputSandbox = {"std.out","std.err"};]
```

# Retrieving Job Output

Once the job is finished, you can easily get its ouput from DIRAC server:
```bash
$ doutput 6726366
# 
$ cat 6726366/std.out 
grid103.lal.in2p3.fr
```

# Other Job Management

Several additional commands are available:
* `dinput` - retrieve InputSandbox (and optionally JDL file) of a given job
* `dlogging` - print status history of a given job
* `dkill` - delete a job
