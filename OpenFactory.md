```
public static void OpenFactory();
```
# Description
Opens the factory options
# Example
This script will initialise the robot then open the factory screen on the successful initialisation event
```
using UnityEngine;
using GenieUnityInterface;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Binding the OpenFactorySettings method to the OnInitializeSuccessEvent event
    // depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent += OpenFactorySettings;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnInitializeSuccessEvent -= OpenFactorySettings;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void OpenFactorySettings(string message)
    {
        GenieInterface.OpenFactory();
    }
}
```
