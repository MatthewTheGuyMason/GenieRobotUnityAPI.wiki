```
public static void RequestRobotName()
```
# Description
Gets the Java side to send a message containing the name of the robot.
# Example
This script initialises the robot then when the OnInitializeSuccessEvent event is triggered it calls the request. When the 
OnRobotNameSentEvent event triggers from the request it calls the LogNameMessage that logs the Name message received.
```
using UnityEngine;
using GenieUnityInterface;
using System.Collections;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Binding the RequestName method to the OnInitializeSuccessEvent 
    // event and the LogNameMessage method to the OnRobotNameSentEvent
    // depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += RequestName;
        GenieMessageReceiver.OnRobotNameSentEvent+= LogNameMessage;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= RequestName ;
        GenieMessageReceiver.OnRobotIDSentEvent-= LogNameMessage;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void RequestName(string message)
    {
        GenieInterface.RequestRobotName();
    }

    private void LogNameMessage(string message)
    {
        Debug.Log("The Name is: " + message);
    }
}
```