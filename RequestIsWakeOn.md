```
public static void RequestIsWakeOn()
```
# Description
Gets the Java side to send a message containing the Wake Up State of the robot.
# Example
This script initialises the robot then when the OnInitializeSuccessEvent event is triggered it calls the request. When the 
OnIsWakeOnSentEvent event triggers from the request it calls the LogIsWakeUpOnMessage that logs the IsWakeUpOn message received.
```
using UnityEngine;
using GenieUnityInterface;
using System.Collections;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Binding the RequestWakeUpState method to the OnInitializeSuccessEvent 
    // event and the LogIsWakeUpOnMessagemethod to the OnIsWakeOnSentEvent
    // depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += RequestWakeUpState;
        GenieMessageReceiver.OnIsWakeOnSentEvent += LogIsWakeUpOnMessage;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= RequestWakeUpState;
        GenieMessageReceiver.OnIsWakeOnSentEvent -= LogIsWakeUpOnMessage;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void RequestWakeUpState(string message)
    {
        GenieInterface.RequestIsWakeOn();
    }

    private void LogWakeUpStateMessage(string message)
    {
        Debug.Log("The Wake Up State is: " + message);
    }
}
```