```
public static void ShutDown()
```
# Description
Shuts the robot down as if you had just pressed the power button.
# Example
This Script initialises the robot then when the OnInitializeSuccessEvent triggers it shutdown.
```
using UnityEngine;
using GenieUnityInterface;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Binding the ShutDown method to the OnInitializeSuccessEvent event
    // depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += ShutDown;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= ShutDown;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void ShutDown(string message)
    {
        GenieInterface.ShutDown();
    }
}
```