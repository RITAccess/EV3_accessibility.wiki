# Design
With a screen size set with the values ```Height = 128 ; Width = 178``` it is important to design the UI to provide maximum information. After consultation with Dr. Ludi, the best method of implementing the UI main menu would be by splitting the screen into 4 quadrants and displaying each menu tab once a tab is selected and clicked.

# Modification
In order to select a menu item in the new menu modifications to the UI.lms file must be made. I've located a possible spot in the code to inject the confirmation code ( AKA pressing the enter key).
Starting on line 551:
```
                                                                     //
  UI_BUTTON(GET_HORZ,Tmp)                                             //      UI_BUTTON(GET_HORZ,Tmp)
  ADD16(State,Tmp,State)                                              //      State += Tmp
  JR_GTEQ16(State,STATE_FIRST,StateGtEqFirst)                         //      if (State < STATE_FIRST)                                                                        
                                                                      //      {
  MOVE16_16(STATE_FIRST,State)                                        //        State = STATE_FIRST                   
                                                                      //
StateGtEqFirst:                                                       //      }             
  JR_LTEQ16(State,STATE_LAST,StateLtEqLast)                           //      if (State > STATE_LAST)                                            
                                                                      //      {
  MOVE16_16(STATE_LAST,State)                                         //        State = STATE_LAST                  
                                                                      //
StateLtEqLast:                                                        //      }            
```
This specific 