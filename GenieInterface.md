# GenieInterface
This class is a static class for calling all the functionality of the robot.
## Public Enums
[DriveModes](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/DriveModes) - This enum contains the different drive modes that control the given units affect the movement functions.

[LEDColours](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/LEDColours) - This enum contains the different colours that the central LED can be show.

[LEDFrequencyModes](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/LEDFrequencyModes) - The different modes for how often the light shines from the LED.

## Public Structs
[AudioMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/AudioMessage) - The struct for storing the audio data and data length given when converting from the message given by the OnAudio callback.

## Public Const Variables.
[MinimumSpeed](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/MinimumSpeed) - The slowest speed that the robot can be set to.

[MaximumSpeed](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/MaximumSpeed) - The fastest speed that the robot can be set to.

## Public Functions
[UnpackAudioMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/UnpackAudioMessage) - Converts the string message to an array of bytes and an int length that the callback originally gave.

[DeinitializeRobot](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/DeinitializeRobot) - De-initialises the genie robot functionality on the Java end.

[Initalize](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/Initalize) - Initialises the genie robot functionality on the Java end.

[MoveBack](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/MoveBack) - Gets the genie robot to move backwards by a given number of units.

[MoveForward](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/MoveForward) - Gets the genie robot to move forwards by a given number of units.

[TurnLeft](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/TurnLeft) - Gets the genie robot to turn to the left.

[TurnRight](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/TurnRight) - Gets the genie robot to turn to the right.

[StopMovement](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/StopMovement) - Ends all current movement of the robot.

[SetDriveMode](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/SetDriveMode) - Set the drive mode of the robot to the one given.

[SetSpeed](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/SetSpeed) - Sets the speed of robot to the given value.

[RequestCurrentDriveMode](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/RequestCurrentDriveMode) - Gets the Java side to send a message containing the current drive mode of the robot.

[RequestCurrentSpeed](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/RequestCurrentSpeed) - 
Gets the Java side to send a message containing the current speed of the robot.

[RequestIsfallPreventionOff](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/RequestIsfallPreventionOff) - 
Gets the Java side to send a message containing the state of the fall prevention

[RequestRobotID](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/RequestRobotID) - Gets the Java side to send a message containing the robot's ID.

[RequestRobotName](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/RequestRobotName) - Gets the Java side to send a message containing the robot's name.

[RequestIsWakeOn](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/RequestIsWakeOn) - Gets the Java side to send a message containing if the wake up is on or off.

[OpenFactory](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/OpenFactory) - Opens the factory options.

[SetLED](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki//SetLED) - Sets the LED to on the front of the genie robot to specific values.

[SetFalling](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/SetFalling) - If the genie robot will allow itself to fall off edges during movement.

[SetWake](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/SetWake) - Sets the wake up state to the given value.

[ShutDown](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/ShutDown) - Shuts the robot down as if you had just pressed the power button.