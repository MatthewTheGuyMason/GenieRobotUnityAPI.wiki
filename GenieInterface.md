# GenieInterface
This class is a static class for calling all the functionality of the robot
## Public Enums
[DriveModes](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/DriveModes) - This enum contains the different drive mode that control the given units effect the movement functions.

[LEDColours](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/LEDColours) - This enum contains the different colours that the central LED can be show.

[LEDFrequencyModes](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/LEDFrequencyModes) - The different modes for how often the light shines on the LED.

## Public Structs
[AudioMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/AudioMessage) - The struct for storing the audio data and data length given when converted from the message given by the OnAudio callback.

## Public Const Variables.
[MiniumSpeed](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/MiniumSpeed) - The slowest speed that the robot can be set to.

[MaximumSpeed](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/MaximumSpeed) - The fastest speed that the robot can be set to.

## Public Functions
[UnpackAudioMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/UnpackAudioMessage) -Converts the string message to set of bytes and a an int length that the callback originally gave.

[DeinitializeRobot](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/DeinitializeRobot) - De-initialises the genie robot functionality on the Java end.

[Initalize](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/Initalize) - Initialises the genie robot functionality on the Java end.

[MoveBack](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/MoveBack) - Gets the genie robot to move backwards by a given number of units.

[MoveForward](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/MoveForward) - Gets the genie robot to move forwards by a given number of units.

[TurnLeft](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/TurnLeft) - Gets the genie robot to turn to the left.

[TurnRight](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/TurnRight) - Gets the genie robot to turn to the right.

[StopMovement](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/StopMovement) - Ends all current movement of the robot.

[SetDriveMode](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/SetDriveMode) - Set the drive mode of the robot to the one given.

[SetSpeed](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/SetSpeed) - Sets the speed of robot to the given value.

[RequestCurrentDriveMode](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/RequestCurrentDriveMode) - Gets the Java side to send a message containing the current drive mode of the robot.

[RequestCurrentSpeed](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/RequestCurrentSpeed) - 
Gets the Java side to send a message containing the current speed of the robot.

[RequestRobotID](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/RequestRobotID) - Gets the Java side to send a message containing the robot's ID.

[RequestRobotName](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/RequestRobotName) - Gets the Java side to send a message containing the robot's name.

[RequestIsWakeOn](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/RequestIsWakeOn) - Gets the Java side to send a message containing if the wake up is on or off.

[OpenFactory](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/OpenFactory) - Opens the factory options.

[SetLED](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/SetLED) - Sets the LED to on the front of the genie robot to specific values.

[SetFalling](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/SetFalling) - If the genie robot will allow itself to fall off edges during movement.

[SetWake](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/SetWake) - Sets the wake up state to the given value.

[SetWake](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/GenieInterface/ShutDown) - Shuts the robot down as if you had just pressed the power button.