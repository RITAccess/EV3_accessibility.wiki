## Virtual Machine Printing
Three functions within the ```lms2012.c``` file has drawn my attention.
* VMPRINT
* SETTERMINALENABLE
* GETTERMINALENABLE

Really, it is the first function to be noted. Considering the contents of the function are not wrapped in ```#ifdef DEBUG```, this would imply that with the VM running VmPrint could possibly be the method of outputting debugging information ( not specific to the system ). 
```
void      VmPrint(char *pString)
{
  if (VMInstance.TerminalEnabled)
  {
    printf("%s",pString);
  }
}


void      SetTerminalEnable(DATA8 Value)
{
  VMInstance.TerminalEnabled  =  Value;
}


DATA8     GetTerminalEnable(void)
{
  return (VMInstance.TerminalEnabled);
}


void      GetResourcePath(char *pString,DATA8 MaxLength)
{
  cMemoryGetResourcePath(VMInstance.ProgramId,pString,MaxLength);
}
``` 


## System Log
Another possible method of printing debugging information could be through the usage of the openlog() and syslog() commands. The following code writes out VM started, to the ```messages.<x>``` file located in the absolute path ```LMS2012_EXT/var/log```. Directly copied:
```Jan 25 12:16:34 arago user.info LMS2012: VM Started``` 
which corresponds with the output below.
```
#if (HARDWARE != SIMULATION)
  openlog(PROJECT,LOG_NDELAY,LOG_USER);
  syslog(LOG_INFO,"VM Started");

  if (argc >= 2)
  {
    snprintf((char*)VMInstance.FirstProgram,MAX_FILENAME_SIZE,"%s",argv[1]);
  }
  else
  {
    snprintf((char*)VMInstance.FirstProgram,MAX_FILENAME_SIZE,DEFAULT_UI);
  }

#else
```
Further examination led to the header ```#include  <syslog.h>```, this header includes openlog() and syslog() that were utilized in the LMS2012 source code. Upon research into the GNU C library syslog.h, it should be noted that closelog(void) should be called after invocation, but if not used Syslog connections are automatically closed on exec or exit.

## Utilizing
I will attempt to utilize VmPrint ( in hopes of seeing immediate debugging via the terminal ), and if that fails utilize syslog to hopefully capture debugging information after the fact. 

## VM Print Results
Attempting to use Syslog resulted in a compilation error, likely missing a necesssary header. 
I am unable to boot into the VM, as plugging UART into the brick results in the system freezing. 
Strange, since the UART was malfunctioning initially ( garbage data once VM started ), but allowing the VM machine to boot.

## Syslog Utilization Results
With the information present, I will try to use syslog correctly in order to log activity in the C_UI source code.
1. Reuse C_UI debug definition to provide optional inclusion of the syslog.h library.
2. If defintions are checked, when active write out to the log file directory. 
3. After a couple of iterations, shutdown and removal of SDCARD for viewing logs stored. 

System logs were not updated when using SYSLOG. Not sure why there is an issue, perhaps I didn't test it enough, or perhaps my implementation is incorrect? 
