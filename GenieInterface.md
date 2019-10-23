# GenieInterface
This class is a static class for calling all the functionality of the robot
### Public Enums
#### DriveModes
This enums contains the differnt drive mode that control the given units effect the movement functions. Distance will mean that the robot will move a given number centimeters. Time will mean the robot moves for a given number of miliseconds
```
Time = 0
Distance = 0
```

#### LEDColours
This different colours that the centeral LED can be show
```
Red = 1,
Green = 2,
Blue = 3,
```
#### LEDFrequencyModes
The different modes for how often the light shines on the LED 
```
Twinkle = 2,
Constant = 4
```
### Public Structs
#### AudioMessage
The struct for storing the audio data and data length given when converted from the message given by the OnAudio callback
### Public Const Variables
#### MiniumSpeed
The slowest speed that the robot can be set to
```
int MinimumSpeed = 1
```

#### MaximumSpeed
The fastest speed that the robot can be set to
```
int MaximumSpeed = 100
```
### Public Functions
#### UnpackAudioMessage
Converts the string message to set of bytes and a an int length that the callback originally gave
```
 AudioMessage UnpackAudioMessage(string audioMessage)
```
returns: A struct that contains an array of bytes for the sound data and int for the data length

#### DeinitializeRobot
De-initializes the genie robot functionality on the Java end
```
void DeinitializeRobot()
```
#### Initalize
Initializes the genie robot functionality on the Java end.
Messages will be sent from the Java side if it is successful or not
```
void Initalize()
```
#### MoveBack
Gets the genie robot to move backwards by a given number of units
```
void MoveBack(int numberOfUnits)
```
Arguments:
  numberofUnits: Either the distance in cm, or the time in ms to move, depending on drive mode
#### MoveForward
Gets the genie robot to move forwards by a given number of units
```
void MoveForward(int numberOfUnits)
```
Arguments:
  numberofUnits: Either the distance in cm, or the time in ms to move, depending on drive mode
#### TurnLeft
Gets the genie robot to turn to the left
```
void TurnLeft(bool turnInPlace, int numberOfUnits)
```
Arguments:
  turnInPlace:    If the robot should use both wheels to turn in place or one and turn in an arc
  numberofUnits:  Either the distance in cm, or the time in ms to move, depending on drive mode
#### TurnRight
Gets the genie robot to turn to the right
```
void TurnRight(bool turnInPlace, int numberOfUnits)
```
Arguments:
  turnInPlace:    If the robot should use both wheels to turn in place or one and turn in an arc
  numberofUnits:  Either the distance in cm, or the time in ms to move, depending on drive mode
#### StopMovement
Ends all current movement of the robot
```
void StopMovement()
```
#### SetDriveMode()
Set the drive mode of the robot to the one given
```
void SetDriveMode(DriveModes driveMode)
```
Arguments:
  driveMode: The drive mode to set the robot to
#### SetSpeed()
Sets the speed of robot to the given value
```
void SetSpeed(uint speed)
```
Arguments:
  speed: The speed to set the robot to
#### RequestCurrentDriveMode
Gets the Java side to send a message containing the current drive mode of the robot
```
void RequestCurrentDriveMode()
```
#### RequestCurrentSpeed
Gets the Java side to send a message containing the current speed of the robot
```
void RequestCurrentSpeed()
```
#### RequestRobotID
Gets the Java side to send a message containing the robot's ID
```
void RequestRobotID()
```
#### RequestRobotName
Gets the Java side to send a message containing the robot's name
```
void RequestRobotName()
```
#### RequestIsWakeOn
Gets the Java side to send a message containing if the wake up is on or off
```
void RequestIsWakeOn()
```
#### OpenFactory
Opens the factory options
```
void OpenFactory()
```
#### SetLED
Sets the LED to on the front of the genie robot to specific values
```
void SetLED(bool off, LEDColours colour, LEDFrequencyModes frequencyMode)
```
Arguments:
  off: if the light should be off
  colour: The colour the light should be
  frequencyMode: The mode for how often the light shines
#### SetFalling
If the genie robot will allow itself to fall off edges during movement (usually best to keep falling off without very good reason as it can risk damaging the robot)
```
void SetFalling(bool fallingAllowed)
```
Arguments:
  fallingAllowed: If the genie robot will allow itself to fall off edges during movement
#### SetWake
 Sets the wake up state to the given value
 ```
 void SetWake(bool wakeUpEnabled)
 ```
Arguments:
  wakeUpEnabled: The value to set the wake up state to
#### ShutDown
Shuts the robot down as if you had just pressed the power button
```
void ShutDown()
```
