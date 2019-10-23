```
public static AudioMessage UnpackAudioMessage(string audioMessage);
```
# Parameters
audioMessage - The message that contains a string version of audio data and data length that should have been sent from the on audio event
# Returns
A struct that contains an array of bytes for the sound data and int for the data length
# Example
This script initialises the robot then waits for the OnAudio event then converts the message given with the event from a string to an AudioMessage and then prints the data to the debug log
```
using UnityEngine;
using GenieUnityInterface;

// Attach this script to a GameObject
// This script expects the GenieMessageReceiver to have already been set up in the scene

public class Example : MonoBehaviour
{
    // Adding and removing the ConvertMessageAndPrint function from the list of events called from the OnAudioEvent depending on if the script is enabled
    private void OnEnable()
    {
        GenieMessageReceiver.OnAudioEvent += ConvertMessageAndPrint;
    }
    private void OnDisable()
    {
        GenieMessageReceiver.OnAudioEvent -= ConvertMessageAndPrint;
    }

    // Start is called before the first frame update
    private void Start()
    {
        GenieInterface.Initalize();
    }

    private void ConvertMessageAndPrint(string message)
    {
        GenieInterface.AudioMessage audioMessage = GenieInterface.UnpackAudioMessage(message);
        Debug.Log("Message Data: " + audioMessage.audioData + " , Message Data Length: " + audioMessage.audioDataLength);
    }
}
```