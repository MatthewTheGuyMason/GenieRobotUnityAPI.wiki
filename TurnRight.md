```
public static void TurnRight(bool turnInPlace, int numberOfUnits)
```
# Parameters
turnInPlace - If the robot should use both wheels to turn in place or one and turn in an arc
numberofUnits - Either the distance in cm, or the time in ms to move, depending on drive mode
# Description 
Gets the genie robot to turn to the right
# Example
This script initialises the robot then on successful initialise it will switch to time drive mode and turn right for 2000 milliseconds (2 seconds).
```
using UnityEngine;
using GenieUnityInterface;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Adding and removing the SetDriveModeAndMove function from the list of events called from the OnInitializeSuccessEvent depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += SetDriveModeAndMove;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= SetDriveModeAndMove;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void SetDriveModeAndMove(string message)
    {
        GenieInterface.SetDriveMode(GenieInterface.DriveModes.Time);
        GenieInterface.TurnRight(2000);
    }
}
```