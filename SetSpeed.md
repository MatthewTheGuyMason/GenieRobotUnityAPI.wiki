```
public static void SetSpeed(uint speed)
```
# Parameters
speed - The speed to set the robot to
# Description
Sets the speed of robot to the given value
# Example
This script initialises the robot then on successful initialise it will set the robot's speed to the mid point between the minimum and maximum speeds and move forwards by 100 units
```
using UnityEngine;
using GenieUnityInterface;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Adding and removing the SetSpeedAndMove function from the list of events called from the OnInitializeSuccessEvent depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += SetSpeedAndMove;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= SetSpeedAndMove;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void SetSpeedAndMove(string message)
    {
        // Gets the mid point of the allowed speed by adding the range / 2 then adding that to the minimum speed
        GenieInterface.SetSpeed(GenieInterface.MinimumSpeed + (GenieInterface.MinimumSpeed - GenieInterface.MinimumSpeed) / 2);
        GenieInterface.MoveForward(100);
    }
}
```