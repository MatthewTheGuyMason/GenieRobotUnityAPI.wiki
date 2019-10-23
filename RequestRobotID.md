```
public static void RequestRobotID()
```
# Description
Gets the Java side to send a message containing the ID of the robot.
# Example
This script initialises the robot then when the OnInitializeSuccessEvent event is triggered it calls the request. When the 
OnRobotIDSentEvent event triggers from the request it calls the LogIDMessage that logs the ID message received.
```
using UnityEngine;
using GenieUnityInterface;
using System.Collections;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Binding the RequestID method to the OnInitializeSuccessEvent 
    //event and the LogIDMessage method to the OnCurrentDriveModeSentEvent
    // depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += RequestID;
        GenieMessageReceiver.OnRobotIDSentEvent+= LogIDMessage;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= RequestID ;
        GenieMessageReceiver.OnRobotIDSentEvent-= LogIDMessage;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void RequestID(string message)
    {
        GenieInterface.RequestRobotID();
    }

    private void LogIDMessage(string message)
    {
        Debug.Log("The drive mode is: " + message);
    }
}
```