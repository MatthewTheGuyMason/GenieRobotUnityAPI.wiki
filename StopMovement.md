```
public static void StopMovement()
```
# Description
Ends all current movement of the robot
# Example
This script will initialise the robot on start then begin it moving forwards forwards for 6 seconds on the successful initialisation event, then stop the movement after 2 seconds

```
using UnityEngine;
using GenieUnityInterface;
using System.Collections;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Adding and removing the DebugSuccess function from the list of events called from the OnInitializeSuccessEvent depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += MoveForward;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= MoveForward;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void MoveForward(string message)
    {
        GenieInterface.SetDriveMode(GenieInterface.DriveModes.Time);
        GenieInterface.MoveForward(6000);
        StartCoroutine(DelayedToStopMovment(2.0f));
    }

    private IEnumerator DelayedToStopMovment(float stopDelaySeconds)
    {
        yield return new WaitForSeconds(stopDelaySeconds);
        GenieInterface.StopMovement();
    }
}
```