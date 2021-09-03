```csharp
using System.Collections;
using System.Collections.Generic;
using System.IO;
using UnityEngine;

public class ReplayManager : MonoBehaviour
{
    [SerializeField] string logFilePath = null;
    [SerializeField] string timeStamp = "";
    [SerializeField] protected string text = " ";
    [SerializeField] float logFileSampleRate = 0.05f;
    [SerializeField] GameObject coinParent = null;
    [SerializeField] GameObject coinPrefab = null;
    [SerializeField] GameObject doorsParent = null;
    [SerializeField] GameObject doorsPrefab = null;
    [SerializeField] GameObject playerParent = null;
    [SerializeField] GameObject playerPrefab = null;
    [SerializeField] GameObject tacticalPrefab = null;
    [SerializeField] List<GameObject> activeCoinsList = new List<GameObject>();
    [SerializeField] List<GameObject> activeDoorsList = new List<GameObject>();
    [SerializeField] List<GameObject> activePlayerList = new List<GameObject>();
    [SerializeField] string[] logSplit;
    [SerializeField] HashSet<string> sceneObjects = new HashSet<string>();
    [SerializeField] List<CoinStruct> coinsInScene = new List<CoinStruct>();
    [SerializeField] List<DoorsStruct> doorsInScene = new List<DoorsStruct>();
    [SerializeField] List<PlayerStruct> playersInScene = new List<PlayerStruct>();

    protected StreamReader reader = null;

    [System.Serializable]
    public class CoinStruct
    {
        public string name;
        public bool found;
        public bool collected;
        public bool exists;
        public Vector3 position;

        public CoinStruct(string _name)
        {
            name = _name;
            found = false;
            collected = false;
            exists = false;
            position = Vector3.zero;
        }

        public void Created()
        {
            exists = true;
        }
    }

    [System.Serializable]
    public class DoorsStruct
    {
        public string name;
        public bool open;
        public bool exists;
        public Vector3 position;
        public float rotationY;

        public DoorsStruct(string _name)
        {
            name = _name;
            open = false;
            exists = false;
            position = Vector3.zero;
            rotationY = 0.0f;
        }

        public void Created()
        {
            exists = true;
        }
    }

    [System.Serializable]
    public class PlayerStruct
    {
        public int id;
        public string type;
        public bool exists;
        public Vector3 position;
        public float rotationY;
        public float cameraRotationX;

        public PlayerStruct(int _id, string _type)
        {
            id = _id;
            type = _type;
            exists = false;
            position = Vector3.zero;
            rotationY = 0.0f;
            cameraRotationX = 0.0f;
        }

        public string PlayerName()
        {
            return "Player_" + type + "_" + id;
        }

        public void Created()
        {
            exists = true;
        }
    }

    public void setUp(string _logFilePath, float _logFileSampleRate)
    {
        logFilePath = _logFilePath;
        logFileSampleRate = _logFileSampleRate;
        startReplay();
    }
    public void ReadFileAtLocation()
    {
        FileStream fileStream = new FileStream(logFilePath, FileMode.Open, FileAccess.ReadWrite);
        reader = new StreamReader(fileStream);
    }

    void startReplay()
    {
        coinParent = new GameObject("CoinParent");
        playerParent = new GameObject("PlayerParent");
        doorsParent = new GameObject("DoorsParent");

        ReadFileAtLocation();
        StartCoroutine("Replaying");
    }

    IEnumerator Replaying()
    {
        for (; ; )
        {
            text = reader.ReadLine();
            if (text == "" || text == null)
            {
                StopCoroutine("Replaying");
                break;
            } else
            {
                logSplit = text.Split(',');
                timeStamp = logSplit[0].Remove(0, 10);

                FindObjectsInScene();
                PopulateObjectsValues();
                CreateUpdateObjectsValues();
            }

            yield return new WaitForSeconds(logFileSampleRate);
        }
    }

    void FindObjectsInScene()
    {
        for (int i = 1; i < logSplit.Length; i++)
        {
            string[] temp = logSplit[i].Split('_');
            if (temp[0].Equals("Player"))
            {
                temp[0] += "_" + temp[1] + "_" + temp[2];
            }
            if (!sceneObjects.Contains(temp[0]))
            {
                sceneObjects.Add(temp[0]);
            }
        }

        foreach (var item in sceneObjects)
        {
            if (item.Substring(0, 4).Equals("Coin"))
            {
                if (coinsInScene.FindIndex(x => x.name.Equals(item)) == -1)
                {
                    coinsInScene.Add(new CoinStruct(item));
                }
            }
            else if (item.Substring(0, 5).Equals("Doors"))
            {
                if (doorsInScene.FindIndex(x => x.name.Equals(item)) == -1)
                {
                    doorsInScene.Add(new DoorsStruct(item));
                }
            }
            else if (item.Substring(0, 6).Equals("Player"))
            {
                if (playersInScene.FindIndex(x => x.PlayerName().Equals(item)) == -1)
                {
                    string[] underScoreSplit = item.Split('_');
                    playersInScene.Add(new PlayerStruct(int.Parse(underScoreSplit[2]), underScoreSplit[1]));
                }
            }
        }
    }

    void PopulateObjectsValues()
    {
        string[] underScoreSplit;
        string[] colonSplit;
        int tempIndex;

        for (int i = 1; i < logSplit.Length; i++)
        {
            underScoreSplit = logSplit[i].Split('_');
            colonSplit = logSplit[i].Split(':');

            if (underScoreSplit[0].Contains("Coin"))
            {
                if (underScoreSplit[1].Contains("Found"))
                {
                    tempIndex = coinsInScene.FindIndex(x => x.name == underScoreSplit[0]);
                    coinsInScene[tempIndex].found = bool.Parse(colonSplit[1]);
                }

                if (underScoreSplit[1].Contains("Collected"))
                {
                    tempIndex = coinsInScene.FindIndex(x => x.name == underScoreSplit[0]);
                    coinsInScene[tempIndex].collected = bool.Parse(colonSplit[1]);
                }

                if (underScoreSplit[1].Contains("Position"))
                {
                    if (underScoreSplit[2].Contains("X"))
                    {
                        tempIndex = coinsInScene.FindIndex(x => x.name == underScoreSplit[0]);
                        Vector3 tempPosition = coinsInScene[tempIndex].position;
                        tempPosition.x = float.Parse(colonSplit[1]);
                        coinsInScene[tempIndex].position = tempPosition;
                    }
                    else if (underScoreSplit[2].Contains("Z"))
                    {
                        tempIndex = coinsInScene.FindIndex(x => x.name == underScoreSplit[0]);
                        Vector3 tempPosition = coinsInScene[tempIndex].position;
                        tempPosition.z = float.Parse(colonSplit[1]);
                        coinsInScene[tempIndex].position = tempPosition;
                    }
                }
            }
            else if (underScoreSplit[0].Contains("Doors"))
            {
                if (underScoreSplit[1].Contains("Open"))
                {
                    tempIndex = doorsInScene.FindIndex(x => x.name == underScoreSplit[0]);
                    doorsInScene[tempIndex].open = bool.Parse(colonSplit[1]);
                }

                if (underScoreSplit[1].Contains("Position"))
                {
                    if (underScoreSplit[2].Contains("X"))
                    {
                        tempIndex = doorsInScene.FindIndex(x => x.name == underScoreSplit[0]);
                        Vector3 tempPosition = doorsInScene[tempIndex].position;
                        tempPosition.x = float.Parse(colonSplit[1]);
                        doorsInScene[tempIndex].position = tempPosition;
                    }
                    else if (underScoreSplit[2].Contains("Z"))
                    {
                        tempIndex = doorsInScene.FindIndex(x => x.name == underScoreSplit[0]);
                        Vector3 tempPosition = doorsInScene[tempIndex].position;
                        tempPosition.z = float.Parse(colonSplit[1]);
                        doorsInScene[tempIndex].position = tempPosition;
                    }
                }

                if (underScoreSplit[1].Contains("Rotation"))
                {
                    if (underScoreSplit[2].Contains("Y"))
                    {
                        tempIndex = doorsInScene.FindIndex(x => x.name == underScoreSplit[0]);
                        doorsInScene[tempIndex].rotationY = float.Parse(colonSplit[1]);
                    }
                }
            }
            else if (underScoreSplit[0].Contains("Player"))
            {
                if (underScoreSplit[3].Contains("Position"))
                {
                    if (underScoreSplit[4].Contains("X"))
                    {
                        tempIndex = playersInScene.FindIndex(x => x.id == int.Parse(underScoreSplit[2]));
                        Vector3 tempPosition = playersInScene[tempIndex].position;
                        tempPosition.x = float.Parse(colonSplit[1]);
                        playersInScene[tempIndex].position = tempPosition;
                    }
                    else if (underScoreSplit[4].Contains("Y"))
                    {
                        tempIndex = playersInScene.FindIndex(x => x.id == int.Parse(underScoreSplit[2]));
                        Vector3 tempPosition = playersInScene[tempIndex].position;
                        tempPosition.y = float.Parse(colonSplit[1]);
                        playersInScene[tempIndex].position = tempPosition;
                    }
                    else if (underScoreSplit[4].Contains("Z"))
                    {
                        tempIndex = playersInScene.FindIndex(x => x.id == int.Parse(underScoreSplit[2]));
                        Vector3 tempPosition = playersInScene[tempIndex].position;
                        tempPosition.z = float.Parse(colonSplit[1]);
                        playersInScene[tempIndex].position = tempPosition;
                    }
                }

                if (underScoreSplit[3].Contains("Rotation"))
                {
                    if (underScoreSplit[4].Contains("Y"))
                    {
                        tempIndex = playersInScene.FindIndex(x => x.id == int.Parse(underScoreSplit[2]));
                        playersInScene[tempIndex].rotationY = float.Parse(colonSplit[1]);
                    }
                }

                if (underScoreSplit[3].Contains("Camera"))
                {
                    if (underScoreSplit[4].Contains("Rotation"))
                    {
                        if (underScoreSplit[5].Contains("X"))
                        {
                            tempIndex = playersInScene.FindIndex(x => x.id == int.Parse(underScoreSplit[2]));
                            playersInScene[tempIndex].cameraRotationX = float.Parse(colonSplit[1]);
                        }
                    }
                }
            }
        }

    }

    void CreateUpdateObjectsValues()
    {
        int tempIndex;

        foreach (var coin in coinsInScene)
        {
            if (coin.exists)
            {
                tempIndex =  activeCoinsList.FindIndex(x => x.name == coin.name);

                if (!activeCoinsList[tempIndex].GetComponent<Coin>().isFound() && coin.found)
                {
                    activeCoinsList[tempIndex].GetComponent<Coin>().onFound();
                }

                if (!activeCoinsList[tempIndex].GetComponent<Coin>().isCollected() && coin.collected)
                {
                    activeCoinsList[tempIndex].GetComponent<Coin>().onCollected();
                }
            } else
            {
                coin.Created();
                GameObject tempCoin = Instantiate(coinPrefab, coin.position, Quaternion.identity);
                tempCoin.GetComponent<Coin>().SetUp("Replay", coin.found, coin.collected);
                tempCoin.name = coin.name;
                tempCoin.transform.SetParent(coinParent.transform);
                activeCoinsList.Add(tempCoin);
            }
        }

        foreach (var doors in doorsInScene)
        {
            if (doors.exists)
            {
                tempIndex = activeDoorsList.FindIndex(x => x.name == doors.name);

                if (activeDoorsList[tempIndex].GetComponent<DoorOpenClose>().IsOpen() != doors.open)
                {
                    activeDoorsList[tempIndex].GetComponent<DoorOpenClose>().OpenClose(doors.open);
                }
            }
            else
            {
                doors.Created();
                GameObject tempDoor = Instantiate(doorsPrefab, doors.position, Quaternion.identity);
                tempDoor.GetComponent<DoorOpenClose>().SetUp("Replay", doors.open);
                tempDoor.transform.rotation = Quaternion.Euler(0, doors.rotationY, 0);
                tempDoor.name = doors.name;
                tempDoor.transform.SetParent(doorsParent.transform);
                activeDoorsList.Add(tempDoor);
            }
        }

        foreach (var player in playersInScene)
        {
            if (player.exists)
            {
                if (player.type.Equals("Tactical"))
                {
                    tempIndex = activePlayerList.FindIndex(x => x.name == player.PlayerName());
                    activePlayerList[tempIndex].transform.position = player.position;
                    activePlayerList[tempIndex].transform.rotation = Quaternion.Euler(0, player.rotationY, 0);
                }
                else
                {
                    tempIndex = activePlayerList.FindIndex(x => x.name == player.PlayerName());
                    activePlayerList[tempIndex].transform.position = player.position;
                    activePlayerList[tempIndex].transform.GetChild(3).transform.rotation = Quaternion.Euler(0, player.cameraRotationX, 0);
                    activePlayerList[tempIndex].transform.rotation = Quaternion.Euler(0, player.rotationY, 0);
                }
            }
            else
            {
                player.Created();
                if (player.type.Equals("Tactical"))
                {
                    GameObject tempPlayer = Instantiate(tacticalPrefab, player.position, Quaternion.identity);
                    tempPlayer.transform.rotation = Quaternion.Euler(0, player.rotationY, 0);
                    tempPlayer.name = player.PlayerName();
                    tempPlayer.transform.SetParent(playerParent.transform);
                    activePlayerList.Add(tempPlayer);
                } else
                {
                    GameObject tempPlayer = Instantiate(playerPrefab, player.position, Quaternion.identity);
                    tempPlayer.transform.rotation = Quaternion.Euler(0, player.rotationY, 0);
                    tempPlayer.transform.GetChild(3).transform.rotation = Quaternion.Euler(0, player.cameraRotationX, 0);
                    tempPlayer.GetComponent<PlayerController>().playerSetup(player.type, "12");
                    tempPlayer.name = player.PlayerName();
                    tempPlayer.transform.SetParent(playerParent.transform);
                    activePlayerList.Add(tempPlayer);
                }
            }
        }
    }
}
```