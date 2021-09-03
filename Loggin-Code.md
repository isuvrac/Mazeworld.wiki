```csharp
using Photon.Pun;
using System.Collections;
using System.Collections.Generic;
using System.IO;
using UnityEngine;
using UnityEngine.Networking;

public class Logger : MonoBehaviour
{
    public static RoomManager Instance;
    public bool logActive = false;
    private StreamWriter writer = null;
    public bool gameStarted = false;
    [SerializeField] string logFilePath = null;
    [SerializeField] List<GameObject> LoggedObjects = new List<GameObject>();
    private string tempLoggedString = null;

    public Parameters parameters;
    public ParameterObjects parameterObjects;

    public bool calibrated = false;

    void Start()
    {
        gameStarted = true;

        // Logger
        if (!File.Exists(Application.persistentDataPath + "/trial_log_" + PhotonNetwork.CurrentRoom.Name + ".csv"))
        {
            logActive = true;
            FileStream file = File.Open(Application.persistentDataPath + "/trial_log_" + PhotonNetwork.CurrentRoom.Name + ".csv", FileMode.OpenOrCreate, FileAccess.ReadWrite);
            writer = new StreamWriter(file);
            StartCoroutine("Logging");
        }
    }

    IEnumerator Logging()
    {
        for (; ; )
        {
            tempLoggedString = "TimeStamp:" + parameters.timeLimit + ",";

            foreach (GameObject LoggedItems in LoggedObjects)
            {
                if (LoggedItems.tag == "Coin")
                {
                    tempLoggedString +=
                        LoggedItems.name + "_Found:" + LoggedItems.GetComponent<Coin>().isFound() + "," +
                        LoggedItems.name + "_Collected:" + LoggedItems.GetComponent<Coin>().isCollected() + "," +
                        LoggedItems.name + "_Position_X:" + LoggedItems.transform.position.x + "," +
                        LoggedItems.name + "_Position_Z:" + LoggedItems.transform.position.z + ",";
                }
                else if (LoggedItems.tag == "Doors")
                {
                    tempLoggedString +=
                        LoggedItems.name + "_Open:" + LoggedItems.GetComponent<DoorOpenClose>().IsOpen() + "," +
                        LoggedItems.name + "_Position_X:" + LoggedItems.transform.position.x + "," +
                        LoggedItems.name + "_Position_Z:" + LoggedItems.transform.position.z + "," +
                        LoggedItems.name + "_Rotation_Y:" + LoggedItems.transform.eulerAngles.y + ",";
                }
                else if (LoggedItems.tag == "Player")
                {
                    string playerType;
                    string playerId = LoggedItems.GetComponent<PhotonView>().ViewID.ToString();
                    if (LoggedItems.name.Equals("TacticalController"))
                    {
                        playerType = "Tactical";
                    }
                    else
                    {
                        playerType = LoggedItems.GetComponent<PlayerController>().GetPlayerType();
                    }
                    tempLoggedString +=
                            "Player_" + playerType + "_" + playerId + "_Position_X:" + LoggedItems.transform.position.x + "," +
                            "Player_" + playerType + "_" + playerId + "_Position_Y:" + LoggedItems.transform.position.y + "," +
                            "Player_" + playerType + "_" + playerId + "_Position_Z:" + LoggedItems.transform.position.z + "," +
                            "Player_" + playerType + "_" + playerId + "_Rotation_Y:" + LoggedItems.transform.eulerAngles.y + ",";

                    if (!LoggedItems.name.Equals("TacticalController"))
                    {
                        tempLoggedString += "Player_" + playerType + "_" + playerId + "_Camera_Rotation_X:" + LoggedItems.GetComponent<PlayerController>().GetCameraRotationX() + ",";
                    }
                }
            }

            writer.WriteLine(tempLoggedString.Remove(tempLoggedString.Length - 1, 1));
            writer.Flush();

            yield return new WaitForSeconds(parameters.logFileSampleRate);
        }
    }

    void OnApplicationQuit()
    {
        if (parameters.timeLimit > 0)
        {
            if (logActive)
            {
                StopCoroutine("Logging");
                logActive = false;
                writer.Close();
                StartCoroutine(Upload(Application.persistentDataPath + "/trial_log_" + PhotonNetwork.CurrentRoom.Name + ".csv"));
            }
        }
    }

    IEnumerator Upload(string s)
    {
        //print(s); // prints the file path as a sanity check
        byte[] logData = File.ReadAllBytes(s); // creates a binary from the file
        WWWForm form = new WWWForm(); //
        form.AddBinaryData("fileToUpload", logData, s, "text/csv"); // field must be "fileToUpload", mimType must be txt or csv, name can be unique
        UnityWebRequest www = UnityWebRequest.Post("https://projects.vrac.iastate.edu/mazeworld/index.php", form); // use the post method (not put) 
        yield return www.SendWebRequest(); //send to the file to the server specified above
        if (www.isNetworkError) Debug.Log(www.error); // prints out error message is upload is unsuccessful
        else Debug.Log("Uploaded " + s); //prints "uploaded" if successful
    }

}

```
