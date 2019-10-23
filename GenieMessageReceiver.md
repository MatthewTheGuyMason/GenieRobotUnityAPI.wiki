This class is a MonoBehaviour script that when attached to a GameObject will rename it to "GenieMessageReceiver" so that it will receive messages from the java library. It will use these messages to trigger static events that relay the messages.
# Public Delegates
[JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) - Delegate for any event in which a message from Java would have been received
# Public Events
OnAudioEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when the genie robot as received audio.

OnCurrentDriveModeSentEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when a requested message for the current drive mode was received.

OnCurrentSpeedSentEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when a requested message for the current speed was received.

OnGenieErrorMessageEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when an error has been received from the interface.

OnInitializeFailedEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called after a failed initialisation.

OnInitializeSuccessEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called after successful initialisation.

OnIsFallPreventionOffSentEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when a requested message for the IsFallPreventionOff state was received.

OnIsWakeOnSentEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when a requested message for the OnIsWakeOn state was received.

OnMovementStopEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when the genie robot has stop moving.

OnLeftArmTouchedEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when the genie robot's left arm has been touched.

OnLeftAndRightArmTouchedEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when the genie robot's left and right arms has been touched at the same time.

OnRightArmTouchedEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when the genie robot's right arm has been touched.

OnRobotIDSentEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when a requested message for the robot's ID was received

OnRobotNameSentEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when a requested message for the robot's name was received

OnSOSLongEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when the user holds down the SOS button

OnTouchWakeUpEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) called when the genie robot has woken up due to touch

OnVoiceWakeUpEvent - [JavaMessage](https://github.com/MatthewTheGuyMason/GenieRobotUnityAPI/wiki/JavaMessage) Called when the genie robot has woken up due to a vocal input