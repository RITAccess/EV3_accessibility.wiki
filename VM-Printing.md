Three functions within the ```lms2012.c``` file has drawn my attention.
* VMPRINT
* SETTERMINALENABLE
* GETTERMINALENABLE
Really, it is the first function that draws my attention. Considering the contents of the function are not wrapped in ```#ifdef DEBUG```, this would imply that with the VM running VmPrint could possibly be the method of outputting debugging information ( not specific to the system ). 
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