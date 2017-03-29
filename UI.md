# UI
Source files for the UI are located in ```~/projects/lms2012/lmssrc/ui```. When invoking ```make program``` in the ```open_first``` directory these files are compiled and copied into the ```~/projects/lms2012/lms2012/Linux_Am1808/sys/ui```. Notice the path differences, the compiled programs are used as dependencies for the LMS2012 Virtual Machine program. 

## UI Modification
The UI.lms file once opened can be very daunting at first glance, here is the basic flow of the program:

### Main
The main body of the virtual machine thread contains handlers for:
* invoking firmware update, the portion before ```ShowVersionWait``` label
* the actual update handler, the code within ```ShowVersionWait``` label
* Invoking the startup screen and scheduler, the ```DontShowVersion``` label

### Call(Scheduler) - State Switching and UI
Once startup is complete, the initial thread is pushed into the background and the scheduler is invoked.
The scheduler manages the sate of the device as well as the UI state. This is more evident in the code 
```
                                                                      //      switch (State)
                                                                      //      {
SwitchState1:                                                         //
  JR_NEQ16(State,STATE_PLAYRECENT,SwitchState2)                       //        case STATE_PLAYRECENT :
                                                                      //        {
  CALL(PlayrecentScreen)                                              //          CALL(PlayrecentScreen)
                                                                      //        }
  JR(SwitchStateEnd)                                                  //        break;
SwitchState2:                                                         //
  JR_NEQ16(State,STATE_FILE,SwitchState3)                             //        case STATE_FILE :
                                                                      //        {
  CALL(FileScreen)                                                    //          CALL(FileScreen)
                                                                      //        }
  JR(SwitchStateEnd)                                                  //        break;
SwitchState3:                                                         //
  JR_NEQ16(State,STATE_APPS,SwitchState4)                             //        case STATE_APPS :
                                                                      //        {
  CALL(AppsScreen)                                                    //          CALL(AppsScreen)
                                                                      //        }
  JR(SwitchStateEnd)                                                  //        break;
SwitchState4:                                                         //
  JR_NEQ16(State,STATE_SETTINGS,SwitchState5)                         //        case STATE_SETTINGS :
                                                                      //        {
  CALL(SettingsScreen)                                                //          CALL(SettingsScreen)
                                                                      //        }
  JR(SwitchStateEnd)                                                  //        break;
SwitchState5:                                                         //
SwitchStateEnd:                                                       //      }
```
The small snippet above indicates the importance of the scheduler and how the different states are handled. 