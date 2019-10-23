```
public static void RequestCurrentDriveMode()
```
# Description
Gets the Java side to send a message containing the current drive mode of the robot.
# Example
This script initialises the robot then when the OnInitializeSuccessEvent event is triggered its call the request. When the 
OnCurrentDriveModeSentEvent event triggers from the request it calls the LogDriveModeMessage that logs the drive mode message received.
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
        GenieMessageReceiver.OnInitializeSuccessEvent += RequestDriveMode;
        GenieMessageReceiver.OnCurrentDriveModeSentEvent += LogDriveModeMessage;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= RequestDriveMode;
        GenieMessageReceiver.OnCurrentDriveModeSentEvent -= LogDriveModeMessage;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void RequestDriveMode(string message)
    {
        GenieInterface.RequestCurrentDriveMode();
    }

    private void LogDriveModeMessage(string message)
    {
        Debug.Log("The drive mode is: " + message);
    }
}
```