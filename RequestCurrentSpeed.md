```
public static void RequestCurrentSpeed()
```
# Description
Gets the Java side to send a message containing the current speed of the robot.
# Example
This script initialises the robot then on the OnInitializeSuccessEvent event is triggered its calls the request. When the 
OnCurrentSpeedSentEvent event triggers from the request it call the LogCurrentSpeedMessage that logs the current speed message received.
```
using UnityEngine;
using GenieUnityInterface;
using System.Collections;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Binding the RequestSpeed method to the OnInitializeSuccessEvent event and the LogCurrentSpeedMessage method to the OnCurrentSpeedSentEvent
    // depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += RequestSpeed;
        GenieMessageReceiver.OnCurrentSpeedSentEvent+= LogCurrentSpeedMessage;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= RequestSpeed;
        GenieMessageReceiver.OnCurrentSpeedSentEvent-= LogCurrentSpeedMessage;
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

    private void LogCurrentSpeedMessage(string message)
    {
        Debug.Log("The current speed is: " + message);
    }
}
```