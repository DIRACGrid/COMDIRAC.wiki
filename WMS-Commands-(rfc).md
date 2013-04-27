RFC #1

Authors: P. Gay

Last Modified: 2013-04-27

Motivation
===========

Job management for end users should be as straightforward as possible.

As with other aspects of COMDIRAC *DCommands*, it is achieved with configurable default behaviour. These defaults are said *configurable* by using Dcommands session options, with profile configuration in `~/.dirac/dcommands.conf` or by using the `dsetenv` command.

Proposed Implementation
=======================

`dinput`
-----------------------
A `dirac-wms-job-get-input` and `dirac-wms-job-get-jdl` equivalent.
```
$ dinput -h
  Retrieve input sandbox of DIRAC jobs
Usage:
  dinput [option|cfgfile] ... JobID ...
Arguments:
  JobID:    DIRAC Job ID 
General options: 
  -o:  --option=         : Option=value to add 
  -s:  --section=        : Set base section for relative parsed options 
  -c:  --cert=           : Use server certificate to connect to Core Services 
  -d   --debug           : Set debug mode (-dd is extra debug) 
  -h   --help            : Shows this help 
 
Options: 
  -D:  --OutputDir=      : destination directory 
  -j   --JDL             : also download job JDL 
  -v   --verbose         : verbose output 
```

 `dkill`
-----------------------
A `dirac-wms-job-kill` and `dirac-wms-job-delete` equivalent.

```
$ dkill -h
  Kill or delete DIRAC job
Usage:
  dkill [option|cfgfile] JobID ...
Arguments:
  JobID: a DIRAC job identifier 
General options: 
  -o:  --option=         : Option=value to add 
  -s:  --section=        : Set base section for relative parsed options 
  -c:  --cert=           : Use server certificate to connect to Core Services 
  -d   --debug           : Set debug mode (-dd is extra debug) 
  -h   --help            : Shows this help 
 
Options: 
  -D   --delete          : delete job 
  -a   --all             : select all jobs 
  -v   --verbose         : verbose output 
```

`doutput`
-----------------------
`dirac-wms-job-get-output` and `dirac-wms-job-get-output-data` equivalent.
```
$ doutput -h
  Retrieve output sandbox for a DIRAC job
Usage:
  doutput [option|cfgfile] ... JobID ...
Arguments:
  JobID:    DIRAC Job ID 
General options: 
  -o:  --option=         : Option=value to add 
  -s:  --section=        : Set base section for relative parsed options 
  -c:  --cert=           : Use server certificate to connect to Core Services 
  -d   --debug           : Set debug mode (-dd is extra debug) 
  -h   --help            : Shows this help 
 
Options: 
  -D:  --OutputDir=      : destination directory 
  -    --Data            : donwload also output data 
  -v   --verbose         : verbose output 
```

`dstat`
-------------------------
Inspired from *PBS qstat*.
```
$ dstat -h
  Retrieve status of DIRAC jobs
Usage:
  dstat [option|cfgfile] 
Arguments: 
General options: 
  -o:  --option=         : Option=value to add 
  -s:  --section=        : Set base section for relative parsed options 
  -c:  --cert=           : Use server certificate to connect to Core Services 
  -d   --debug           : Set debug mode (-dd is extra debug) 
  -h   --help            : Shows this help 
 
Options: 
  -u:  --User=           : job owner 
  -    --Status=         : select job by status 
  -a   --StatusAll       : display jobs of any status 
  -    --JobGroup=       : select job by job group 
  -    --JobName=        : select job by job name 
  -    --Fmt=            : display format (pretty, csv, json) 
  -    --JobDate=        : age of jobs to display 
  -    --Fields=         : display list of fields 
```

`dsub`
----------------------
Job submission command. As opposed to `dirac-wms-job-submit`, **dsub** command generates a JDL for job submission on the fly, based on a very simple default JDL (can be configured by user by setting option "jdl" in its DCommands session environment).

Default JDL can be replaced by a user provided JDL (`--JDL` option).

Moreover, user can override these JDL settings by providing commandline options (e.g. for changing job name, etc.)

```
$ dsub -h
  Submit jobs to DIRAC WMS
Usage:
  dsub [option|cfgfile] [executable [--] [arguments...]]
Arguments:
  executable: command to be run inside the job. 
              If a relative path, local file will be included in InputSandbox
              If no executable is given, standard input will be read for executable contents
  arguments: arguments to pass to executable
             if some arguments are to begin with a dash '-', prepend '--' before them 
General options: 
  -o:  --option=         : Option=value to add 
  -s:  --section=        : Set base section for relative parsed options 
  -c:  --cert=           : Use server certificate to connect to Core Services 
  -d   --debug           : Set debug mode (-dd is extra debug) 
  -h   --help            : Shows this help 
 
Options: 
  -J:  --JDL=            : JDL file or inline 
  -N:  --JobName=        : job name 
  -E:  --StdError=       : job standard error file 
  -O:  --StdOutput=      : job standard output file 
  -    --OutputSandbox=  : job output sandbox 
  -    --InputSandbox=   : job input sandbox 
  -    --OutputData=     : job output data 
  -    --InputData=      : job input data 
  -    --OutputPath=     : job output data path prefix 
  -    --OutputSE=       : job output data SE 
  -    --CPUTime=        : job CPU time limit (in seconds) 
  -    --Site=           : job Site list 
  -    --BannedSite=     : job Site exclusion list 
  -    --Platform=       : job Platform list 
  -    --Priority=       : job priority 
  -    --JobGroup=       : job JobGroup 
  -    --Parametric=     : comma separated list or named parameters or loops (in the form<start>:<stop>:<step>) 
  -v   --verbose         : verbose output 
```
