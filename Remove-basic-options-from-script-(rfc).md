RFC #2

Authors: P. Gay

Last Modified: 2013-04-28

# Motivation

All DIRAC commands, based on DIRAC.Core.Base.Script module inherit the same basic options:
```
General options: 
  -o:  --option=         : Option=value to add 
  -s:  --section=        : Set base section for relative parsed options 
  -c:  --cert=           : Use server certificate to connect to Core Services 
  -d   --debug           : Set debug mode (-dd is extra debug) 
  -h   --help            : Shows this help 
```

In the COMDIRAC DCommands context, it generally doesn't fit user needs, apart from the `-h` option which is obviously important. For example, it is quite unlikely that a DCommands user would want to connect with the server certificate (`-c` option), or use the debug mode.
 
In the meantime, `-o`, `-s`, `-d` short options would be evidently useful in some DCommands scripts options. Think of `-d` and `-s` for `drepl` command.

Additionally, `DIRAC.Core.Base.Script` derived scripts see all "*.cfg" arguments borrowed in `Script.localCFG.cliAdditionalCFGFiles`. This forbids users to manipulate any "*.cfg" file!

# Proposed Implementation

There are two (more?) possibilities:

1. Rewrite all COMDIRAC scripts commandline parsing with Python standard modules `optparse` or `argparse`.
1. Directly manipulate `DIRAC.Core.Base.Script.localCFG.commandOptionList` to remove basic options and get back "*.cfg" arguments from `DIRAC.Core.Base.Script.localCFG.cliAdditionalCFGFiles`