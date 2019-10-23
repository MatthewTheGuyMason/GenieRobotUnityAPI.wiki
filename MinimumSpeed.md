```
public const int MinimumSpeed = 1;
```
# Description
The slowest speed that the robot can be set to.
# Example
This script initialises the robot then on successful initialise it will set the robot's speed to 50 and move forward by 100 units.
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
        GenieInterface.SetSpeed(50);
        GenieInterface.MoveForward(100);
    }
}
```