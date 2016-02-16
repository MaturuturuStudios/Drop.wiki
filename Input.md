#Actual Input

| Action              | Axis          | Keys in keyboard          | Keys in gamepad          |
| ------------------- |:-------------:| :------------------------:| ------------------------:|
| Horizontal movement | Horizontal    |  a/d     right/left       | Left Joystick horizontal |
| Vertical movement   | Vertical      |  s/w     up/down          | NONE                     |
| Jump                | Jump          |  Space                    | Y                        |
| Increment size      | NONE          |  + numpad                 | NONE                     |
| Decrement size      | NONE          |  - numpad                 | NONE                     |
| Change    size      | NONE          | [1-9] non numpad          | NONE                     |
| Add drop            | NONE          | 7 numpad                  | NONE                     |
| Remove drop         | NONE          | 8 numpad                  | NONE                     |
| Change to drop      | NONE          | [1-4] numpad              | NONE                     |
| Change previous drop| NONE          | 5 numpad                  | NONE                     |
| shoot???            | NONE          | z                         | NONE                     |
| Change shoot state  | NONE          | x                         | NONE                     |

#Suggestion!!
| Action              | Axis          | Keys in keyboard          | Keys in gamepad          |
| ------------------- |:-------------:| :------------------------:| ------------------------:|
| Change shoot state  | Fire1         | left ctrl                 | mouse 0                  |
| Shoot               | Fire2         | left alt                  | mouse 1                  |
| Move shoot          | Horizontal/Vertical | adsw up/down/left/right | left joystick        |

(on shoot state, do the next to stop the drop and use adsw to move the trayectory)  
_parameters=new CharacterControllerParameters();  
_parameters.movementControl = CharacterControllerParameters.MovementControl.None;  
 GetComponent<CharacterControllerCustom>().Parameters = _parameters;  
  
//to recover the motion control  
 GetComponent<CharacterControllerCustom>().Parameters = null;  