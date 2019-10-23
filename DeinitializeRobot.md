```
public static void DeinitializeRobot();
```
# Description
De-initialises the genie robot functionality on the Java end
# Example
This script initialises the robot on start then de-initialises the robot when the SOS Long event is called (This would be called when the user holds down the red button for a few seconds)
```
using UnityEngine;
using GenieUnityInterface;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Adding and removing the DeInitRobot function from the list of events called from the OnSOSLongEvent depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnSOSLongEvent += DeInitRobot;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnSOSLongEvent -= DeInitRobot;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void DeInitRobot(string message)
    {
        GenieInterface.DeinitializeRobot();
    }
}

```