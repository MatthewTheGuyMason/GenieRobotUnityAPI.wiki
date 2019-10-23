# Values
```
Time = 0,
Distance = 1,
```
# Description
This enums contains the different drive modes that control how the given units effect the movement functions. Distance will mean that the robot will move a given number centimetres. Time will mean the robot moves for a given number of milliseconds.
# Example
This script initialises the robot then on successful initialise it will switch to time drive mode and move forward for 2000 milliseconds (2 seconds).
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
        GenieInterface.MoveForward(2000);
    }
}
```