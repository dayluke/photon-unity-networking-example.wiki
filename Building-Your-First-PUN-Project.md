1. [Setup](#setup)
2. [Creating a Lobby](#creating-a-lobby)
3. [Creating a Game](#creating-a-game)
4. [Pulling It All Together](#pulling-it-all-together)

# Getting Started
## Setup
First and foremost, install the **free** [PUN2 package](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) from the Unity Asset Store. Import all the scripts and assets it asks you to. It should prompt you with a "PUN Setup Wizard", asking you to provide an email address or 'AppId'.

![PUN Setup Wizard](https://doc.photonengine.com/Docs/img/image003.png)

Go ahead and enter your email address; this will register you to the Photon services and you should receive an email confirming this. For testing purposes, it isn't necessary to further your account details or add a password, however, if you wish to use PUN outside of testing, I would recommend completing your account creation.

## Creating a Lobby
### Photon Server Settings
Once you've finished importing the PUN plugin, you should be able to find a 'PhotonServerSettings' asset. This is used to configure a lot of the settings that your implementation of PUN will use, for example in the `ConnectUsingSettings` method. I set the 'FixedRegion' property to `eu` as this will always be the closest region to me. Also change the 'PUN Logging' to `Full`, as this will enable us to see everything that is happening behind the scenes in the Console Log.

### Lobby Scene
If you haven't already, create a new scene - call it something suitable, such as 'Lobby'. We'll create some assets that we will use later:
* Create a canvas, in the scene, and add a Text GameObject as a child to the canvas, setting the text as "Connecting...".
* Create a panel, as a child of the canvas, again. Add a button and an InputField as children to this panel. Alter the text component in both of these children as you see fit.
* Create a C# script called 'LobbyManager', and attach this to an empty GameObject called 'Lobby Manager'. Double click on the script you've just created to edit it. First of all, let's started by adding some namespaces which we will use within the script:
```c#
using UnityEngine;
using UnityEngine.UI;
using Photon.Pun;
using Photon.Realtime;
```
We will also need to inherit our class from the `MonoBehaviourPunCallbacks`, instead of Unity's `MonoBehaviour`. This is because PUN exposes some crucial methods, through this class, making it very easy to do implement many multiplayer features.
```c#
public class LobbyManager : MonoBehaviourPunCallbacks
```
Ok, awesome. Now let's add some variables to our script. I have commented all of these so you can better understand their use, however, when we come to use them in code or editor I will attempt to explain the reason for using them.
```c#
const string playerNamePrefKey = "PlayerName"; // Used to store the players name in player prefs.

[SerializeField] private string gameSceneName = ""; // Used to change scene when we are join a room.
[SerializeField] private GameObject controlPanel = null; // Used to show/hide the play button and input field.
[SerializeField] private GameObject progressLabel = null; // Used to display "Connecting..." to once the Connect() funtion is called.
[SerializeField] private InputField playerNameInput = null; // Used to retrieve the player's entered nickname.
[SerializeField] private byte maxPlayersPerRoom = 5; // Used to set a limit to the number of players in a room.

private string gameVersion = "1"; // Used to separate users from each other by gameVersion.
private bool isConnecting; // Used to stop us from immediately joining the room if we leave it.
```
A key mechanic to understand about PUN is its master client system. A master client holds all of the main functionality of the game, whereas a regular user is just a player that is connected to the same room/game as a master client. An optional one-line method that can be fairly useful is:
```c#
private void Awake()
{
        // Means we can use PhotonNetwork.LoadLevel() on the master client and all clients in the same room sync their level automatically
        PhotonNetwork.AutomaticallySyncScene = true;
}
```

The `Awake` method is called "when the script instance is being loaded". This means it will be called before the `Start` method, which is used to display the play button and player name input field:
```c#
private void Start()
{
        controlPanel.SetActive(true);
        progressLabel.SetActive(false);
}
```

Now, let's get into the nitty-gritty stuff: the `Connect` method. The `Connect` method is a fairly large one, so I've tried to break it up and easier to read using comments:
```c#
public void Connect()
{
        if (playerNameInput.text == "") // If the players input is blank, print an error.
        {
            Debug.LogError("Assets/Scripts/Launcher: No username has been set.");
            return;
        }

        // Otherwise, set the player prefs variable to the player's input, and set it as their photon network nickname.
        PlayerPrefs.SetString(playerNamePrefKey, playerNameInput.text);
        PhotonNetwork.NickName = playerNameInput.text;

        // Hide the play button and the player name input field, and show the 'connecting...' text.
        controlPanel.SetActive(false);
        progressLabel.SetActive(true);

        isConnecting = true; // Stops us from immediately joining the room, again, if we leave.

        if (PhotonNetwork.IsConnected) // Are we connected to the Photon Online Server?
        {
            // Attempt joining a Random Room. If it fails, we'll get notified in OnJoinRandomFailed() and we'll create one.
            PhotonNetwork.JoinRandomRoom();
        }
        else
        {
            // Otherwise, connect to Photon Online Server.
            PhotonNetwork.GameVersion = gameVersion;
            PhotonNetwork.ConnectUsingSettings();
        }
}
```


Now that we have handled most of the user-made scripts, we need to override some methods from the `MonoBehaviourPunCallbacks` class, which we used to inherit this script from. We do this to add custom functionality, as well as print helpful messages to the console log. These methods haven't been commented very much as a description can be seen in their `Debug.Log...` methods that we call. There are 4 methods which we will override:
```c#
public override void OnConnectedToMaster()
{
        if (isConnecting)
        {
            Debug.Log("Assets/Scripts/Launcher: OnConnectedToMaster() was called.");
            PhotonNetwork.JoinRandomRoom(); //Try and join a potential existing room, else, we'll call OnJoinRandomFailed().
        }
}


public override void OnDisconnected(DisconnectCause cause)
{
        controlPanel.SetActive(true);
        progressLabel.SetActive(false);
        Debug.LogWarningFormat("Assets/Scripts/Launcher: OnDisconnected() was called with reason {0}.", cause);
}

public override void OnJoinRandomFailed(short returnCode, string message)
{
        Debug.Log("Assets/Scripts/Launcher: OnJoinRandomFailed() was called, as no random room available, so we create one by calling PhotonNetwork.CreateRoom.");
        PhotonNetwork.CreateRoom(null, new RoomOptions { MaxPlayers = maxPlayersPerRoom });
}

public override void OnJoinedRoom()
{
        Debug.LogFormat("We load the {0}", gameSceneName);
        PhotonNetwork.LoadLevel(gameSceneName);
        Debug.Log("Assets/Scripts/Launcher: OnJoinedRoom() called, so this client is now in a room.");
}
```
And, with that, we have completed our first PUN script. Congratulations! Before playing this, you will need to make sure this script is attached to a GameObject, and assign some components to the exposed fields in the inspector. Assign the `Control Panel` and `Progress Label` as the panel and 'Connecting...' text that you created earlier. Also, assign the input field to the `Player Name Input`. Add an 'OnClick' event to the button which you created by selecting the `Connect` method in the dropdown. This method will be called when you press the button.

You should be able to play the scene, and click the play button, which, in turn, should display a bunch of messages to the console log saying things such as 'Connected to master, and 'JoinedRoom', etc. You may also get an error, saying that you haven't assigned a game scene name, or a scene doesn't exist with this name. We will fix this and move onto programming the main hunk and multiplayer part of the game - with player movement and instantiation, in the next section.

## Creating a Game
So, now that we've finished making the Lobby scene for our example project, let's create a game scene - named 'Game'. Set the `Game Scene Name` of the Lobby Manager (in the Lobby scene) to the name of the game scene that you've just created. Ok, we'll now create a Game Manager to handle player joining and leaving the room.

### Game Manager
Start by creating a new script called 'GameManager', and let's add the namespaces, as we did last time, and inherit it from the `MonoBehaviourPunCallbacks` class:
```c#
using UnityEngine;
using UnityEngine.SceneManagement;
using Photon.Pun;
using Photon.Realtime;

public class GameManager : MonoBehaviourPunCallbacks
```
As before, we'll move on by creating a couple of variables:
```c#
[SerializeField] private string lobbySceneName = ""; // Used to change to the lobby scene, if the player leaves.
[SerializeField] private GameObject playerPrefab = null; // Used to spawn a player prefab model.
```
In the `Start` method, we will instantiate (spawn/clone) the player prefab, so that the player can take control of a character. Using PUN, we can create a networked GameObject, which "must have a PhotonView component (and a ViewID) as identifier via the network". PUN's instantiate method looks for a prefab matching the string you passed it, in the 'Resources' folder.
```c#
private void Start()
{
        PhotonNetwork.Instantiate(playerPrefab.name, new Vector3(Random.Range(-2, 2), 1f, Random.Range(-2, 2)), Quaternion.identity);
}
```
Next, let's created methods to handle if the player leaves the room. Because we are using networking, we need to tell the network that the player has decided to leave, so we call:
```c#
public override void OnLeftRoom()
{
        SceneManager.LoadScene(lobbySceneName); // Sends us back to the lobby scene.
}

public void LeaveRoom()
{
        PhotonNetwork.LeaveRoom(); // Tells the network that we're leaving the room.
}
```
The next few methods that we'll write are mainly for debugging purposes, as they are useful to see when a player leaves or enters a room. These methods can be altered to add functionality, however.
```c#
private void LoadArena()
{
        if (!PhotonNetwork.IsMasterClient)
        {
            Debug.LogError("PhotonNetwork : Trying to Load a level but we are not the master client");
        }
        
}

public override void OnPlayerEnteredRoom(Player other)
{
        Debug.LogFormat("OnPlayerEnteredRoom() {0}", other.NickName); // not seen if you're the player connecting


        if (PhotonNetwork.IsMasterClient)
        {
            Debug.LogFormat("OnPlayerEnteredRoom IsMasterClient {0}", PhotonNetwork.IsMasterClient); // called before OnPlayerLeftRoom
        }
}


public override void OnPlayerLeftRoom(Player other)
{
        Debug.LogFormat("OnPlayerLeftRoom() {0}", other.NickName); // seen when other disconnects


        if (PhotonNetwork.IsMasterClient)
        {
            Debug.LogFormat("OnPlayerLeftRoom IsMasterClient {0}", PhotonNetwork.IsMasterClient); // called before OnPlayerLeftRoom
        }
}
```
And with that, we have finished creating the GameManager script. Go ahead, and create an empty GameObject in the 'Game' scene, and attach this script. Assign the `Lobby Scene Name` to whatever your lobby scene is called (e.g. 'Lobby'), and we'll create a prefab to be assigned to the `Player Prefab` variable in the next section.

### Player Prefab
We're going to need to create a player prefab to spawn every time a player enters the room. To do this, we'll start by adding a Capsule GameObject to the game scene. As usual, be sure to name this GameObject something appropriate, such as "Player (Prefab)". Add a rigidbody component, with a frozen X and Z rotation, as well as a Photon View component and a Photon Transform View component. Ensure that only the position and rotation checkboxes are ticked in the transform view component, and add this to the 'Observed Components' in the Photon View component. This should change the 'Observe option' to "Unreliable on change" - if not, do this now.

We're also going to want to add some children GameObjects to the player - let's start by adding a Camera GameObject as a child. Alter the transform of the Camera so that it is viewing from a first-person angle (I suggest Position: (0, 0.6, 0), with Rotation: (0, 0, 0)).

We'll also add a health bar to the player so that we can see how much health each player has remaining. To do this, add a canvas as a child to the Player Prefab.

### Player Movement
Create yet another C# script, called something along the lines of 'PlayerMovement' or 'PlayerController'. Add this script to the Player Prefab.

As always, we start by adding namespaces, inheriting and adding variables:
```c#
using UnityEngine;
using UnityEngine.UI;
using Photon.Pun;
using Photon.Realtime;

public class PlayerMovement : MonoBehaviourPunCallbacks
{
[SerializeField] private float speed = 5; // Used to change the speed at which the player moves.
[SerializeField] private int mouseSensitivity = 1; // Used to alter the sensitivity of the mouse.
[SerializeField] private int maxHealth = 100; // Used to initialise the player's health.
[SerializeField] private int currentHealth = 100; // Used to keep track of the player's health.
[SerializeField] private int damage = 25; // Used to damage the receiving player.
[SerializeField] private Image healthSlider = null; // Used to update the health bar above the player.

private Rigidbody rb; // Used to control the player's movement and apply physics to the player.
private Camera cameraGO; // Used to control the player's looking and camera movement.
```

We shall assign some of these variables values in the `Start` method, and disabled any other player's camera so that we are only viewing through our own player's eyes:
```c#
private void Start()
{
        rb = GetComponent<Rigidbody>(); // Retrieves the rigidbody component in the player.
        cameraGO = GetComponentInChildren<Camera>(); // Gets the Camera component in the children of the player.
        currentHealth = maxHealth; // Initialises the player's health to the value in maxHealth.

        if (!photonView.IsMine) // if we are not controlling this player, then disable the camera on them.
        {
            cameraGO.enabled = false;
        }

        // Sets the name of the player's gameobject to the name they set at the beginning.
        gameObject.name = photonView.Owner.NickName;
}
```

Next, we will move on to processing movement. We use the `FixedUpdate` method instead of the usual `Update` method as we are handling physics, here. Ignore the photonView.RPC(blah blah blah) for the moment, I will explain more on this in a minute:
```c#
private void FixedUpdate()
{
        // We only process Inputs if we are the local player
        if (photonView.IsMine)
        {
            Move();

            if (Input.GetButtonDown("Fire1"))
            {
                // Ensures that the Attack method is called on all clients.
                photonView.RPC("Attack", RpcTarget.All);
            }
        }
}

private void Move()
{
        // Player movement
        float x = Input.GetAxisRaw("Horizontal");
        float z = Input.GetAxisRaw("Vertical");

        // TransformDirection() converts from local space into world space as the input is local.
        Vector3 dir = transform.TransformDirection(new Vector3(x, 0, z) * speed);
        rb.velocity = dir; // Add our movement to our rigidbody component.

        // Mouse rotation
        float mouseX = Input.GetAxis("Mouse X");
        float mouseY = Input.GetAxis("Mouse Y");

        Vector3 playerRotation = new Vector3(0, mouseX, 0) * mouseSensitivity;
        transform.Rotate(playerRotation); // Rotate the player when looking left or right.

        Vector3 cameraRotation = new Vector3(-mouseY, 0, 0) * mouseSensitivity;
        cameraGO.transform.Rotate(cameraRotation); // Rotate the camera when looking up or down.
}
```

Now, for attacks, we will need to update the health bar for every client in the connected room. We do this by setting the `Attack` method as an RPC (remote procedure call). This means that it will be called on all clients/instances of the game, and so every user will have the up-to-date health bar for each and every player. As you may have seen in the previous code block, using an RPC also requires us to use a specific call method - `photonView.RPC("Attack", RpcTarget.All)`. The 'RpcTarget.All' means that we call the method on all the clients in the room.
```c#
[PunRPC] // Very important as this is an RPC method.
private void Attack()
{
        RaycastHit hit;
        
        // Does the raycast hit anything directing in front of the way we are facing?
        if (Physics.Raycast(transform.position, cameraGO.transform.forward, out hit, 1000))
        {
            // It does, but is the object we hit tagged with the 'Player' tag?
            if (hit.transform.gameObject.CompareTag("Player"))
            {
                // Yes, it is. Therefore, we can deduct health from the player.
                PlayerMovement player = hit.transform.gameObject.GetComponent<PlayerMovement>();
                if (player.currentHealth > damage)
                {
                    player.currentHealth -= damage;
                    player.healthSlider.fillAmount = (float)player.currentHealth / player.maxHealth;
                }
                else
                {
                    // We destroy the receiving player's gameobject as they are now dead.
                    PhotonNetwork.Destroy(player.gameObject);
                }
            }
        }

        // Used to show the player's hit direction in the Unity Editor.
        Debug.DrawRay(transform.position, cameraGO.transform.forward * 100, Color.red);
}
```
Having done that, we have actually finished all of the scripting required.

## Pulling It All Together

Create a Plane GameObject, and name it "Floor". This will be what our players move around on.
Make sure all your scenes are added to the build settings and build to an empty folder. Open the <Game Name>.exe it has created inside that folder, and click the play button in the editor. Clicking play in the Unity Editor makes the editor instance of the game the master, which means we are able to see more debug messages in the console. After your editor instance is in the game scene, click the play button in the .exe instance. You should now - if you have successfully followed the guide - see your other instance somewhere on the plane. You will be able to 'hit' the player and their health will be deducted on both instances. Congrats on your first multiplayer project! If you experienced any problems or found any errors/bugs, please let me know or refer to the project that I have published to this repo.