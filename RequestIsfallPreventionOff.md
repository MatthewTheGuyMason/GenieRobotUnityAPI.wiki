```
public static void RequestIsfallPreventionOff()
```
# Description
Gets the Java side to send a message containing the fall prevention of the robot.
# Example
This script initialises the robot then when the OnInitializeSuccessEvent event is triggered it calls the request. When the 
OnIsFallPreventionOffSentEvent event triggers from the request it calls the LogFallPreventionStateMessage that logs the fall prevention state message received.
```
using UnityEngine;
using GenieUnityInterface;
using System.Collections;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Binding the RequestFallPreventionStatemethod to the OnInitializeSuccessEvent 
    // event and the LogFallPreventionStateMessagemethod to the RequestFallPreventionState
    // depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += RequestFallPreventionState;
        GenieMessageReceiver.OnIsFallPreventionOffSentEvent+= LogFallPreventionStateMessage;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= RequestFallPreventionState;
        GenieMessageReceiver.OnIsFallPreventionOffSentEvent-= LogFallPreventionStateMessage;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void RequestFallPreventionState(string message)
    {
        GenieInterface.RequestIsFallPreventionOff();
    }

    private void LogFallPreventionStateMessage(string message)
    {
        Debug.Log("The fall prevention off state is: " + message);
    }
}
```