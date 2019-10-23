```
public static void SetFalling(bool fallingAllowed)
```
# Parameters
fallingAllowed - If the genie robot will allow itself to fall off edges during movement.
# Description
If the genie robot will allow itself to fall off edges during movement (usually best to keep falling off without very good reason as it can risk damaging the robot).
# Example
This script will initialises the robot then on the OnInitializeSuccessEvent will disable the falling.
```
using UnityEngine;
using GenieUnityInterface;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Binding the DisableFalling method to the OnInitializeSuccessEvent event
    // depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += DisableFalling;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= DisableFalling;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void DisableFalling(string message)
    {
        GenieInterface.SetFalling(false);
    }
}
```