```
public static void SetWake(bool wakeUpEnabled)
```
# Parameters
wakeUpEnabled - The value to set the wake up state to
# Description
Sets the wake up state to the given value
# Example
This script initialises the robot then when the OnInitializeSuccessEvent is triggered it sets the Wake up to be disabled
```
using UnityEngine;
using GenieUnityInterface;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Binding the DisableWake method to the OnInitializeSuccessEvent event
    // depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += DisableWake;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= DisableWake;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void DisableWake(string message)
    {
        GenieInterface.SetWake(false);
    }
}
```

