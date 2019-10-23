```
public static void RequestCurrentSpeed()
```
# Description
Gets the Java side to send a message containing the current speed of the robot.
# Example
This script initialises the robot then on the OnInitializeSuccessEvent event is triggered its calls the request. When the 
OnCurrentDriveModeSentEvent event triggers from the request it call the LogDriveModeMessage that logs the speed message received.
```
using UnityEngine;
using GenieUnityInterface;
using System.Collections;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Binding the RequestDriveMode method to the OnInitializeSuccessEvent event and the LogDriveModeMessage method to the OnCurrentDriveModeSentEvent
    // depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += RequestSpeed;
        GenieMessageReceiver.OnCurrentSpeedSentEvent+= LogDriveModeMessage;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= RequestSpeed;
        GenieMessageReceiver.OnCurrentSpeedSentEvent-= LogDriveModeMessage;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void RequestSpeed(string message)
    {
        GenieInterface.RequestCurrentSpeed();
    }

    private void LogDriveModeMessage(string message)
    {
        Debug.Log("The drive mode is: " + message);
    }
}
```