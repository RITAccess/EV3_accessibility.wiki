# Design
With a screen size set with the values ```Height = 128 ; Width = 178``` it is important to design the UI to provide maximum information. After consultation with Dr. Ludi, the best method of implementing the UI main menu would be by splitting the screen into 4 quadrants and displaying each menu tab once a tab is selected and clicked.

# Modification
In order to select a menu item in the new menu modifications to the UI.lms file must be made. Below are starting points.

## Screen Selection
Selecting the left or right buttons updates a STATE variable which is handled in a switch case:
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
                                                                      //
  UI_BUTTON(GET_HORZ,Tmp)                                             //      UI_BUTTON(GET_HORZ,Tmp)
  ADD16(State,Tmp,State)                                              //      State += Tmp
  JR_GTEQ16(State,STATE_FIRST,StateGtEqFirst)                         //      if (State < STATE_FIRST)        // Restrict to first                                                          
                                                                      //      {
  MOVE16_16(STATE_FIRST,State)                                        //        State = STATE_FIRST                   
                                                                      //
StateGtEqFirst:                                                       //      }             
  JR_LTEQ16(State,STATE_LAST,StateLtEqLast)                           //      if (State > STATE_LAST)        // Restrict to last                                    
                                                                      //      {
  MOVE16_16(STATE_LAST,State)                                         //        State = STATE_LAST                  
                                                                      //
StateLtEqLast:                                                        //      }            
                                                                          //      }            
```
This specific portion assigns the state once the horizontal buttons have been pressed. Once a state has been assigned and checked, a new variable will need to be made that indicates the user has confirmed confirmation ( pressed the enter button ). This new variable will be used in the state switch cases. If the enter button has been pressed, the subroutine for a screen will be invoked. 

### Drawing Modifications
Drawing sources are located in the UI makefile, it specifies the sources for each individual screen. The locations that must be modified are in the individual subroutines that handle screen display such as ```PlayrecentScreen```

The menu drawings, I feel, should be made to display within the switch statements since the scheduler subroutine will be responsible for grabbing the 'enter' key input. 