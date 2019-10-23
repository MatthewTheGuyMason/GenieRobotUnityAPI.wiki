```
Twinkle = 2,
Constant = 4
```
# Description
The different modes for how often the light shines on the LED
# Example
This script initialises the robot then on successful initialise it will set the LED to be On, Red and constant rather then flashing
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
        GenieMessageReceiver.OnInitializeSuccessEvent += SetLEDRedConstant;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= SetLEDRedConstant;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void SetLEDRedConstant(string message)
    {
        GenieInterface.SetLED(false, GenieInterface.LEDColours.Red, GenieInterface.LEDFrequencyModes.Constant);
    }
}
```