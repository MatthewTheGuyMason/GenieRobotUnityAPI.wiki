```
public static void SetLED(bool off, LEDColours colour, LEDFrequencyModes frequencyMode)
```
# Parameters
off - If the light should be off.

colour - The colour the light should be.

frequencyMode - The mode for how often the light shines.
# Description
Sets the LED to on the front of the genie robot to specific values
# Example
This script initialises the robot then on successful initialise it will set the LED to be On, Red and constant rather then flashing
```
using UnityEngine;
using GenieUnityInterface;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Adding and removing the SetLEDRedConstant function from the list of events called from the OnInitializeSuccessEvent depending on if the script is enabled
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