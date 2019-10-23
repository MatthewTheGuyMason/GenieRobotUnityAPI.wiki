```
public static void Initalize()
```
# Description
Initializes the genie robot functionality on the Java end.
Messages will be sent from the Java side if it is successful or not
# Example
This Script initialises the robot on start and debugs a message if it has failed or succeeded
```
using UnityEngine;
using GenieUnityInterface;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Adding and removing the DebugSuccess function from the list of events called from the OnInitializeSuccessEvent 
    // and DebugFailure to OnInitializeFailedEvent depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += DebugSuccess;
        GenieMessageReceiver.OnInitializeFailedEvent += DebugFailure;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= DebugSuccess;
        GenieMessageReceiver.OnInitializeFailedEvent -= DebugFailure;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void DebugSuccess(string message)
    {
        Debug.Log("Successful initialization");
    }

    private void DebugFailure(string message)
    {
        Debug.Log("Failed initialization");
    }
}
```